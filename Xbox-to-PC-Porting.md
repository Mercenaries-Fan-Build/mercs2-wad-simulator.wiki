# Xbox-to-PC Porting

Mercenaries 2 shipped on both the Xbox 360 and the PC, baked from the same source
assets for opposite-endian targets. That single fact is what makes porting both
possible and necessary: the 360 disc is a complete, authoritative copy of the
game's data — but every multi-byte field in it is byte-swapped for the console's
PowerPC target, and some payloads are not merely reordered, they are a different
*shape*. This page is the pipeline that lifts 360 content onto the PC, plus the
one tool that normalizes the PC executable itself.

The **content** pipeline stands on [mercs2_formats](mercs2_formats), which owns the shared
vocabulary it speaks — chunk tags, type hashes, schema parsing,
the Mercs2 CRC32, texture size math, the STFS reader, the big-endian FFCS/ASET/
PTHS parsers, the `sges` codec, and the patch-WAD assembler. None of the format
knowledge is re-derived by the porting tools; they sequence the primitives that
crate already implements. (The one exception is [securom_unwrap](securom_unwrap), a
standalone PE/executable normalizer with no dependency on `mercs2_formats` — it
transforms the game binary, not WAD content.)

## The core problem: big-endian → little-endian

The Xbox 360 is big-endian PowerPC; the PC is little-endian x86. A console WAD
block therefore cannot be handed to the PC engine as-is. The naive fix — sweep
the block and `swap_bytes` every u32 — is not a shortcut; **it is a crash.**
Several embedded payloads change layout across the port, not just byte order, and
a flat swap corrupts them in ways that pass a size check and then take down the
loader. The canonical example: a Havok packfile stores class names as ASCII
strings; swap those as u32 and the loader can no longer resolve a class by name,
dying with `STATUS_OBJECT_NAME_NOT_FOUND` → access violation.

So the conversion is **structure-aware**.

## The converter: `ucfx_byteswap`

[ucfx_byteswap](ucfx_byteswap) converts one *decompressed* UCFX block from 360
big-endian to PC little-endian. It parses the entry table and the per-entry UCFX
descriptor tables, dispatches on chunk tag, and swaps ECS component fields at
their *schema-declared* widths — then re-encodes the payloads that genuinely need
rebuilding rather than swapping:

- **Havok packfiles** (`ANIM`, `PHY2`) — section-aware: header, section headers
  and classname signatures swap as u32, but the classname strings and `__types__`
  stay raw, and `__data__` converts with per-class field widths. (Only the
  *animation* classes are registered; a `PHY2` collision packfile degenerates to
  a u32 sweep plus a repair — so treat converted physics with suspicion.)
- **Textures** — GPU-tiled DXT is untiled to a linear PC mip chain and given a
  rebuilt PC `INFO` header; the body shrinks, so the container is reframed.
- **Wavebanks** — a codec transcode: mono Xbox-ADPCM is a lossless nibble-swap,
  stereo is a full decode → re-encode, and XMA is decoded via `ffmpeg` → PCM → PC
  IMA.
- **Lua bytecode** (`BINN`), **mesh vertex declarations**, and **terrain meshes**
  each get their own genuine re-encode, not a swap.

The design commitment that makes this trustworthy: **anything it could not
convert with a typed swap is surfaced loudly, not swapped silently.** Unknown
schema type codes, `schm` parse failures, catch-all u32 fallbacks, and
registered-but-unvalidated tags all flow into a coverage report
(`--report-schema-coverage`). A body that took a fallback path may well be wrong;
the choice is to make that visible rather than to emit a clean-looking block.

`ucfx_byteswap` sits *below* the WAD container — its input must already be
decompressed, and it returns raw block bytes. It is both a library and a CLI, and
its main consumer calls it in-process.

## The driver: `dlc_port`

[dlc_port](dlc_port) is the pipeline that turns a whole Xbox 360 DLC package into
a PC `vz-patch.wad` overlay. The 360 DLC ships as a signed STFS container
(sometimes wrapped in a RAR) whose payload is a big-endian FFCS index — the same
archive shape as the retail WAD, but structured as a patch. `dlc_port` reads that
container, drives [ucfx_byteswap](ucfx_byteswap)'s `convert_block` over every
block, and reassembles the result as an FFCS patch WAD.

Its value is the *ordering and the gates*, and two of those gates are worth
naming because a naive port gets them wrong:

- **The `sges` round-trip is a hard gate.** Each converted block is recompressed,
  then immediately decompressed again and byte-compared; any mismatch aborts the
  whole run. Codec asymmetries never reach the output WAD.
- **ASET rows are routed by content, not by arithmetic.** The DLC's block indices
  are not a contiguous run, so the obvious `idx − min(idx)` rebase misroutes —
  measured as 1045 texture rows landing on the wrong block. Instead every ASET
  row is routed to whichever converted block actually contains its `asset_hash`.

`dlc_port` deliberately omits bootstrap/import-chain injection: the DLC ships its
own master script and boots as its own level, so it is not grafted into the base
Venezuela script. The binary prints a note to that effect on every run — that is
expected output, not a warning.

## The extractors: pulling content out of PC blocks

Distinct from the 360 → PC *conversion* above, two stage-2 tools extract
structured content out of already-PC (little-endian) decompressed blocks, for the
webapp and downstream tooling. They are grouped with porting because they share
the same format layer and pipeline scripts:

- **[havok_extract](havok_extract)** — finds every Havok 5.5.0-r1 packfile
  embedded in a blob and writes exact `.bin` slices, convex-hull OBJs, and a
  structured manifest. It walks the packfile structure properly (section headers →
  virtual fixups → local fixups → class instances) instead of the old Python
  heuristic that byte-scanned for vertex runs and produced denormal garbage. All
  the parsing lives in `mercs2_formats::havok`; this crate only formats output.
- **[destruction_extract](destruction_extract)** — reads one decompressed block
  and emits a `destruction.json` describing each model's HIER/SWIT destruction
  state machine (which breakable pieces exist and what state each is in). A thin
  CLI over `mercs2_formats::orchestrator`; its intact/break/static classification
  is a known-superseded heuristic, but the parsing underneath is authoritative.

## The executable: `securom_unwrap`

Getting content onto the PC is only half the job; the PC executable itself ships
wrapped in SecuROM 7.x. [securom_unwrap](securom_unwrap) turns a
cracked-but-**decrypted** PC exe into a SecuROM-free one, *statically*, by doing
exactly two things and nothing else:

1. **Repoint the entry point** from the SecuROM loader stub to the real original
   entry point (`WinMainCRTStartup`), so no protection-trigger code runs.
2. **Rebuild a clean import directory** listing only the game's own imports,
   dropping the SecuROM loader's duplicate descriptors.

Every section is preserved byte-for-byte — including SecuROM's own, because the
game's real code is *spliced* into those sections and reached by jump/call, so
deleting them would break the game. (A double-blind study on this project
established that fully devirtualizing the ~700 spliced macros was weeks of work
for zero functional gain; run-to-OEP is the robust transform.) It decrypts
nothing, never touches code bytes, never runs the exe, and never hits the network
— a preservation tool for a legally-owned copy.

## The whole shape

```mermaid
graph LR
  subgraph "360 DLC → PC overlay"
    stfs[Xbox 360 DLC<br/>RAR / STFS] --> port[dlc_port]
    port -->|per block| swap[ucfx_byteswap<br/>BE → LE]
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
  fmt -.-> swap
  fmt -.-> hav
  fmt -.-> dest
```

Verify the overlay a port produces with [wad_simulator](wad_simulator), and
diagnose a run that hangs with [loadprobe](loadprobe).

## See also

- [ucfx_byteswap](ucfx_byteswap) — the structure-aware BE → LE block converter
- [dlc_port](dlc_port) — the 360 DLC → PC `vz-patch.wad` driver
- [havok_extract](havok_extract) · [destruction_extract](destruction_extract) —
  stage-2 content extractors
- [securom_unwrap](securom_unwrap) — the PC executable normalizer
- [mercs2_formats](mercs2_formats) — the format/codec layer under the whole
  pipeline
- [wad_simulator](wad_simulator) — inspect a ported overlay
- [Home](Home) · [Architecture](Architecture)
