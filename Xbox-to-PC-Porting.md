# Xbox-to-PC Porting

Mercenaries 2 shipped on both the Xbox 360 and the PC, baked from the same source
assets for opposite-endian targets. That single fact is what makes porting both
possible and necessary: the 360 disc is a complete, authoritative copy of the
game's data — but every multi-byte field in it is byte-swapped for the console's
PowerPC target, and some payloads are not merely reordered, they are a different
*shape*. This page is the pipeline that lifts console content onto the PC, the two
extractors that pull structured content out of PC blocks, and the one tool that
normalizes the PC executable itself.

The **content** pipeline stands on [mercs2_formats](mercs2_formats), which owns
every format it speaks — chunk tags, type hashes, schema parsing, the Mercs2
CRC32, texture size math, the STFS reader, the big-endian FFCS/INDX/ASET/PTHS
parsers, the `sges` codec, the patch-WAD assembler, and the big-endian → little-
endian block converter itself (`mercs2_formats::be_to_le`). The porting tools
sequence those primitives; none of them re-derives format knowledge. (The one
exception is [securom_unwrap](securom_unwrap), a standalone PE rewriter with no
dependency on `mercs2_formats` — it transforms the game binary, not WAD content.)

## The core problem: big-endian → little-endian

The Xbox 360 is big-endian PowerPC; the PC is little-endian x86. A console WAD
block therefore cannot be handed to the PC engine as-is. The naive fix — sweep
the block and `swap_bytes` every u32 — is not a shortcut; **it is a crash.**
Several embedded payloads change layout across the port, not just byte order, and
a flat swap corrupts them in ways that pass a size check and then take down the
loader. The canonical example: a Havok packfile stores class names as ASCII
strings in `__classnames__`; swap those as u32 and the loader can no longer
resolve a class by name, dying with `STATUS_OBJECT_NAME_NOT_FOUND` → access
violation.

So the conversion is **structure-aware**.

## The converter: `ucfx_byteswap`

[ucfx_byteswap](ucfx_byteswap) converts one *decompressed* UCFX block from 360
big-endian to PC little-endian. Its library is a re-export of
`mercs2_formats::be_to_le` (`aset`, `audio`, `convert`, `havok`, `lua`, `report`,
`validate`), so `ucfx_byteswap::convert::convert_block` and the formats module are
the same code; the crate adds the CLI. Per block the converter re-emits the entry
table and the per-entry UCFX descriptor tables little-endian, dispatches on chunk
tag, swaps ECS component fields (`Layer`, `WorldEntityData`, `GuidMap`) at their
*schema-declared* widths, recomputes container sizes and `CSUM` trailers — and
re-encodes the payloads that genuinely need rebuilding rather than swapping:

- **Havok packfiles** (`ANIM`, `PHY2`) — section-aware: header, section headers
  and classname signatures swap as u32, the classname strings and `__types__`
  stay raw, and `__data__` converts with per-class field widths. Only the
  *animation* classes are registered in the class-layout table; for a `PHY2`
  collision packfile the `__data__` swap is a u32 sweep plus an embedded
  `layoutRules` repair.
- **Textures** — GPU-tiled DXT is untiled to a linear PC mip chain and given a
  rebuilt 34-byte PC `INFO` header; the body shrinks, so the container is reframed.
- **Wavebanks** — each embedded clip is decoded by its record's codec byte and
  re-emitted as little-endian PCM16 (`format = 0x02`). PCM is byte-swapped; XMA and
  XMA2 (Xbox) and MP3 (PS3) are decoded with `ffmpeg`. Streamed records keep their
  `.pws` offset, shifted by the PC 4-byte `.pws` header. The Xbox-ADPCM → MS-IMA
  transcode (mono nibble-swap, stereo decode/re-encode) is the separate PWS/VO path,
  `audio::transcode_pws_xbox_to_pc`.
- **Lua bytecode** (`BINN`) — not a swap: an unluac disassemble, the endianness
  flipped, then reassemble. This runs the `java` executable and unluac jar the
  caller names (`--java` / `--unluac` on the CLI, a `LuaTools` value in the library);
  a block holding `BINN` fails to convert without them.
- **Mesh vertex declarations** — Xbox 12-byte element records become the 8-byte
  PC `D3DVERTEXELEMENT9` array.
- **Terrain meshes** — a genuine re-encode: `STRM` vertices widen, indices are
  de-stripped, and the data area is rebuilt and reframed.

The design commitment that makes this trustworthy: **anything it could not
convert with a typed swap is surfaced loudly, not swapped silently.** Unknown
schema type codes, `schm` parse failures, components with no schema, catch-all
u32 fallbacks, and registered-but-unvalidated tags all flow into a coverage report
(`--report-schema-coverage`). A post-conversion validation pass checks the output
(entry-table integrity, `CSUM`, descriptor bounds, float sanity, `IBUF` bounds);
`--strict` makes a validation error fatal and writes nothing.

External tools the converter runs: a JRE plus the unluac jar (Lua bytecode only),
and `ffmpeg` with XMA decoders (XMA wavebanks only). `ffmpeg` is resolved from the
`MERCS2_FFMPEG` environment variable, then a `tools/ffmpeg/bin/` folder found
walking up from the executable or the working directory, then `PATH`; none found
is an error.

`ucfx_byteswap` sits *below* the WAD container — its input must already be
decompressed, and it returns raw block bytes. Its main consumer,
[dlc_port](dlc_port), calls `convert_block` in-process.

```bash
ucfx_byteswap block_be.bin --output block_le.bin --java /path/to/java --unluac /path/to/unluac.jar
ucfx_byteswap block_le.bin --validate-only
```

## The driver: `dlc_port`

[dlc_port](dlc_port) is the binary that turns a whole DLC package into a PC
`vz-patch.wad` overlay. The 360 DLC ships as an STFS container (sometimes wrapped
in a RAR) whose payload is a big-endian FFCS index — the same archive shape as the
retail WAD, structured as a patch. `dlc_port` loads that container (`--x360-rar`,
extracted by the `--unrar` or `--bsdtar` program you name; or `--x360-stfs` for an
STFS container or a raw `.doh`), `sges`-decompresses each block (or passes a bare
`XFCU` entry table through), runs `convert_block` over it, recompresses it, and
assembles the result as an FFCS patch WAD. `--java` and `--unluac` are always
required, because the DLC carries Lua bytecode. `--list-blocks` prints the block
table and converts nothing; `--start-block` / `--max-blocks` narrow the range.

Its value is the *ordering and the gates*, and three of those are worth naming
because a naive port gets them wrong:

- **The `sges` round-trip is a hard gate.** Each converted block is recompressed,
  then immediately decompressed again and byte-compared; any mismatch aborts the
  whole run. Codec asymmetries never reach the output WAD.
- **ASET rows are routed by content, not by arithmetic.** The DLC's block indices
  are not a contiguous run, so the obvious `idx − min(idx)` rebase misroutes —
  measured as 1045 texture rows landing on the wrong block. Instead every ASET
  row, per-block and `0xFFFF` "global" alike, is routed to whichever converted
  block actually contains its `asset_hash`, with its `type_id` refined from that
  entry's `type_hash`. Rows owned by no shipped block are dropped, so the retail
  WAD resolves those assets instead of a dangling patch row shadowing them.
- **Missing script and string-DB rows are synthesised.** A script or stringdb
  entry in a converted block that has no ASET row gets one.

A block that fails to decompress or convert is counted as skipped and the run
continues; the summary line prints the converted and skipped counts, and a run
that converts nothing fails.

`--x360-stfs` also accepts a PS3 big-endian SCFF. Paired with
`--xbox-doh-oracle <Xbox DOH>`, every PS3 block the descriptor walker refuses as
`PS3 compact decl detected` is replaced by the Xbox DOH's converted block with the
same primary `name_hash`; a refused block the Xbox DOH does not hold fails the
whole run, naming the hash and both container paths.

`dlc_port` deliberately omits bootstrap/import-chain injection: the DLC ships its
own master script (`dlc01`) and boots as its own level via
`LevelBootstrap.LoadLevel("dlc01", "dlc01")`, so it is not grafted into the base
Venezuela script. The binary prints a `NOTE` to that effect on every run that assembles
an output WAD — that is expected output, not a warning. `--list-blocks` and failed
runs exit before it.

## The extractors: pulling content out of PC blocks

Distinct from the 360 → PC *conversion* above, two stage-2 tools extract
structured content out of already-PC (little-endian) decompressed blocks, for the
webapp and downstream tooling. Both are thin CLIs over `mercs2_formats`:

- **[havok_extract](havok_extract)** — `havok_extract <blob> --out-dir <dir>
  [--emit-convex-obj]` finds every Havok 5.5.0-r1 packfile embedded in a blob (the
  magic is searched for, not assumed at offset 0) and writes each packfile's exact
  `.bin` slice (sized from its section headers), optional convex-hull OBJs, and a
  `manifest.json` (schema `mercs2_havok/2`) with a class census and shapes tagged
  `convex` / `box` / `capsule` / `sphere` / `mopp` / `mesh` / `other`. The decoder in
  `mercs2_formats::havok` walks the packfile structure (section headers → virtual
  fixups → local fixups → class instances). `--max-len` is accepted and ignored.
  Exit codes: 0 ok, 1 I/O error, 2 usage.
- **[destruction_extract](destruction_extract)** — `destruction_extract <blob>
  --out-dir <dir>` reads one decompressed block and writes a `destruction.json`
  (schema `mercs2_destruction/1`) with, per model container, its HIER nodes, its
  `INDX` table, and its PHY2 convex hulls placed in model space. The per-node
  `intact` / `break_piece` / `static` label comes from
  `mercs2_formats::orchestrator::classify`, a structural heuristic over the `SWIT`
  switch list; the recovered state machine (`parse_state_machine` +
  `machine_node_enable`) is in the same module, and the label is not ground truth.

## The executable: `securom_unwrap`

Getting content onto the PC is only half the job; the PC executable itself ships
wrapped in SecuROM 7.x. [securom_unwrap](securom_unwrap) turns a
cracked-but-**decrypted** PC exe into a SecuROM-free one, *statically*:

1. **Repoint the entry point** from the SecuROM loader stub to the real original
   entry point (`WinMainCRTStartup`), so no protection-trigger code runs. The OEP
   is derived automatically; `--oep <hex RVA>` overrides it.
2. **Rebuild a clean import directory** listing only the game's own imports,
   dropping the SecuROM loader's duplicate descriptors.

Every section is preserved byte-for-byte — including the ones it treats as
SecuROM's (`stext`, `sitext`, `srdata`, `sdata`, `sidata`, `.securom`, `reloaded`,
matched case-insensitively, plus any named with `--securom-section`), because the game's real code
is *spliced* into those sections and reached by jump/call, so deleting them would
break the game. `--large-address-aware` additionally sets
`IMAGE_FILE_LARGE_ADDRESS_AWARE` (`0x0020`) in the file header. It decrypts
nothing, never touches code bytes, never runs the exe, and never hits the network
— a preservation tool for a legally-owned copy.

```bash
securom_unwrap in.exe out.exe --large-address-aware
```

## The whole shape

```mermaid
graph LR
  subgraph "360 DLC → PC overlay"
    stfs[Xbox 360 DLC<br/>RAR / STFS / DOH] --> port[dlc_port]
    port -->|per block| swap[convert_block<br/>BE → LE]
    swap --> port
    port --> patch[vz-patch.wad]
  end
  subgraph "content extraction (PC blocks)"
    blocks[decompressed<br/>PC blocks] --> hav[havok_extract]
    blocks --> dest[destruction_extract]
  end
  subgraph "executable"
    exe[decrypted PC exe] --> sec[securom_unwrap]
    sec --> clean[SecuROM-free exe]
  end
  fmt[mercs2_formats] -.underpins.-> port
  fmt -.be_to_le.-> swap
  fmt -.-> hav
  fmt -.-> dest
```

Verify the overlay a port produces with [wad_simulator](wad_simulator), and
diagnose a run that hangs with [loadprobe](loadprobe).

## See also

- [ucfx_byteswap](ucfx_byteswap) — the structure-aware BE → LE block converter
- [dlc_port](dlc_port) — the DLC → PC `vz-patch.wad` driver
- [havok_extract](havok_extract) · [destruction_extract](destruction_extract) —
  stage-2 content extractors
- [securom_unwrap](securom_unwrap) — the PC executable normalizer
- [mercs2_formats](mercs2_formats) — the format/codec layer under the whole
  pipeline
- [wad_simulator](wad_simulator) — inspect a ported overlay
- [Home](Home) · [Architecture](Architecture)
