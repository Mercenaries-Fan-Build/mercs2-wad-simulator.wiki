# securom_unwrap

Turn a SecuROM-cracked-but-**decrypted** Mercenaries 2 PC executable into a SecuROM-free one — statically, by restoring the real entry point and a clean import table, while keeping every section (including SecuROM's) byte-for-byte.

**Kind:** library + CLI (single `securom_unwrap` binary). **Maturity:** mature and self-contained — a complete PE32 rewriter with a real parser, an OEP walker, import partitioning, and unit tests; not a stub. **Dependencies:** only [`clap`](https://docs.rs/clap) (derive) for the CLI; the library itself has zero third-party dependencies and no disassembler.

## What it is / why it exists

SecuROM 7.x on Mercenaries 2 (PC) protects the game with *code-splicing*: chunks of the game's own code are relocated into SecuROM-named sections (`Stext`, `.securom`, …) and reached by `jmp`/`call` from `.text`. You cannot just delete those sections — a double-blind reverse-engineering study on this project established that removing the protection runtime that way would require devirtualizing ~700 spliced macros, which was proven not worth it (weeks of work, zero functional gain).

The robust transform is the standard "run-to-OEP" endgame, applied **statically** to an image whose code is already decrypted on disk. `securom_unwrap` does exactly two things and nothing else:

1. **Repoint the entry point** from the SecuROM/loader stub to the real original entry point (`WinMainCRTStartup`), so none of the protection trigger code ever runs.
2. **Rebuild a clean import directory** listing only the game's own imports, dropping the SecuROM loader's duplicate import descriptors.

Every section is preserved verbatim, so the relocated game code that SecuROM splices into its own sections keeps working. The result needs no disc, activation, online check, or crack loader.

This is a preservation tool for a legally-owned copy. It **does not decrypt anything** and never touches the game's code bytes — it edits only PE headers and data directories. The input image must already have decrypted code on disk (for example a RELOADED-unpacked build); this crate deliberately does not decrypt SecuROM sections. It also never runs the executable and never contacts a network — read-in / read-out only.

## Where it fits

This is a **Porting & Extraction** tool, sitting alongside [dlc_port](dlc_port), [havok_extract](havok_extract), and [destruction_extract](destruction_extract). Where those extract game *content*, `securom_unwrap` normalizes the game *executable* so the rest of the toolchain (and the game itself) can run without the SecuROM loader in the way. See [Xbox-to-PC-Porting](Xbox-to-PC-Porting) and the project's licensing/SecuROM code map for the full analysis behind the run-to-OEP decision.

It is standalone: nothing in the crate graph depends on it, and it depends on nothing in the workspace (`clap` only). It is marked `publish = false` and is intentionally excluded from the crates.io release set — it ships only as a binary on the GitHub release.

## Usage

CLI synopsis:

```bash
securom_unwrap <input.exe> <output.exe> [--oep <hex-rva>] [--securom-section <name>]...
```

Real example — the OEP is derived automatically:

```bash
securom_unwrap mercs2-decrypted.exe mercs2-securom-free.exe
```

```text
OEP            : 0x005ee71c  (was 0x006a1200)
IAT directory  : 0x006a0000 ..+0x4c8
kept imports   : 12
    KERNEL32.dll     142 thunks
    USER32.dll       61 thunks
    ...
dropped SecuROM: 2 [dplayx.dll, sr.dll]
wrote          : mercs2-securom-free.exe (24117248 bytes)
```

Override the auto-derived OEP with a hex RVA when the heuristic does not match your build, or name extra SecuROM sections (repeatable):

```bash
securom_unwrap in.exe out.exe --oep 0x5ee71c
securom_unwrap in.exe out.exe --securom-section .myprot
```

As a library, the whole transform is one call returning the new bytes plus a `Report`:

```rust
use securom_unwrap::{unwrap, Options};

let input = std::fs::read("mercs2-decrypted.exe")?;
let (out_bytes, report) = unwrap(&input, &Options::default())?;
std::fs::write("mercs2-securom-free.exe", &out_bytes)?;
println!(
    "OEP 0x{:08X} -> 0x{:08X}; kept {} imports, dropped {}",
    report.original_entry, report.oep, report.kept.len(), report.dropped.len()
);
```

Key public items:

- **`unwrap(data: &[u8], opts: &Options) -> Result<(Vec<u8>, Report)>`** — the entire transform. Purely in-place header/directory edits (entry point, import & IAT data directories, checksum, import-table truncation), so the output keeps the input's section layout byte-for-byte.
- **`derive_oep(pe: &Pe) -> Result<u32>`** — follows the loader stub with a tiny hand-rolled opcode walker (no disassembler) until it lands on the `call;jmp` `WinMainCRTStartup` signature.
- **`Pe<'a>`** — a minimal read-only PE32 view: `parse`, `rva_to_off`, `section_of`, `data_dir`, plus `image_base`/`entry`/`sections`.
- **`Options`** — `oep: Option<u32>` (override; else derived) and `securom_sections: Vec<String>` (defaults to `DEFAULT_SECUROM_SECTIONS`).
- **`Report`** — `original_entry`, `oep`, `kept`/`dropped` (`Vec<ImportEntry>`), `iat_rva`, `iat_size`.
- **`DEFAULT_SECUROM_SECTIONS`** — `["stext", "sitext", "srdata", "sdata", "sidata", ".securom", "reloaded"]` (matched case-insensitively).
- **`Error`** — `NotPe`, `Truncated`, `NoImportDir`, `OepNotFound`, `ImportsNotPrefix`.

## Key concepts / gotchas

- **PE32 only.** The parser rejects anything without `MZ` / `PE\0\0` / optional-header magic `0x10b`. This targets the 32-bit Mercenaries 2 build; a 64-bit image is `Error::NotPe`.
- **Input must already be decrypted.** The crate does not decrypt SecuROM sections. Feed it a build whose code is decrypted on disk (e.g. RELOADED-unpacked). SecuROM sections are *kept* — they hold real spliced game code — only their *import descriptors* are dropped.
- **A SecuROM import descriptor is identified by where its First Thunk (IAT) lives**, not by DLL name: if the thunk array sits inside a section named in `securom_sections`, the descriptor is dropped. The section stays in the output regardless.
- **Game imports must form a leading prefix.** The transform truncates the descriptor array after the last game import, so it assumes all kept (game) descriptors come first and all SecuROM ones follow. If they are interleaved, a blind truncation would drop real imports, so it bails with `Error::ImportsNotPrefix` (needs a full import-table rebuild rather than truncation).
- **The import terminator can live past end-of-file.** SecuROM's terminator descriptor may sit in a section's zero-padded virtual tail (raw size < virtual size), i.e. past the file's actual bytes. The descriptor walk treats "would read past the buffer" as the end of the array, which is why `rva_to_off` maps by `vsize.max(raw_size)`.
- **CheckSum is zeroed** so the Windows loader skips checksum validation on the rewritten image.
- **OEP heuristic and its escape hatch.** `derive_oep` single-steps a short, linear stub via a fixed opcode table (`mov`/`push`/`call`/`nop`/`jmp` short & near, etc.), capped at 64 steps, and stops on the `call;jmp` CRT-start signature. Any opcode it does not know, or a stub longer/twistier than expected, returns `Error::OepNotFound` — pass `--oep` to override. If the entry already points at the CRT-start signature, it is returned unchanged (already clean).

## See also

- [dlc_port](dlc_port), [havok_extract](havok_extract), [destruction_extract](destruction_extract) — sibling Porting & Extraction tools
- [Xbox-to-PC-Porting](Xbox-to-PC-Porting) — broader PC-porting context
- [Getting-Started](Getting-Started), [Architecture](Architecture), [Home](Home)
