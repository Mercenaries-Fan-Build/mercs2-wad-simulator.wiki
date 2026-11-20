# securom_unwrap

Turn a SecuROM-cracked-but-**decrypted** Mercenaries 2 PC executable into a SecuROM-free one — statically, by restoring the real entry point and a clean import table, while keeping every section (including SecuROM's) byte-for-byte.

**Kind:** library + binary (single `securom_unwrap` CLI). **Dependencies:** only [`clap`](https://docs.rs/clap) (derive) for the CLI; the library itself has no third-party dependencies and no disassembler.

## What it is / why it exists

SecuROM 7.x on Mercenaries 2 (PC) protects the game with *code-splicing*: chunks of the game's own code are relocated into SecuROM-named sections (`Stext`, `.securom`, …) and reached by `jmp`/`call` from `.text`. You cannot just delete those sections — a double-blind reverse-engineering study on this project established that removing the protection runtime that way would require devirtualizing ~700 spliced macros (weeks of work, zero functional gain).

The robust transform is the standard "run-to-OEP" endgame, applied **statically** to an image whose code is already decrypted on disk. `securom_unwrap` does two things:

1. **Repoint the entry point** from the SecuROM/loader stub to the real original entry point (`WinMainCRTStartup`), so none of the protection trigger code ever runs.
2. **Rebuild a clean import directory** listing only the game's own imports, dropping the SecuROM loader's duplicate import descriptors.

With `--large-address-aware` it also sets one header bit (below). Every section is preserved verbatim, so the relocated game code that SecuROM splices into its own sections keeps working. The result needs no disc, activation, online check, or crack loader.

This is a preservation tool for a legally-owned copy. It **does not decrypt anything** and never touches the game's code bytes — it edits only PE headers and data directories. The input image must already have decrypted code on disk (for example a RELOADED-unpacked build). It never runs the executable and never contacts a network — read-in / read-out only.

## Where it fits

This is a **Porting & Extraction** tool, sitting alongside [dlc_port](dlc_port), [havok_extract](havok_extract), and [destruction_extract](destruction_extract). Where those extract game *content*, `securom_unwrap` normalizes the game *executable* so the game can run without the SecuROM loader in the way. Its `Pe` type is also a general read-only PE32 header view other tools can use.

It depends on nothing in the workspace (`clap` only). It is a publishable workspace member: its `Cargo.toml` sets no `publish = false` and carries the workspace `license` / `repository`, and the workspace registers it in `[workspace.dependencies]` as `securom_unwrap = { path = …, version = "0.1.0" }`. Its binary is also in the asset list of every target the code repo's `.github/workflows/release.yml` publishes.

## Usage

```
securom_unwrap [OPTIONS] <INPUT> <OUTPUT>
```

| Flag / arg | Meaning |
| --- | --- |
| `<INPUT>` | Input PE (already decrypted, e.g. a RELOADED-unpacked build). A 32-bit PE32 image. |
| `<OUTPUT>` | Output path for the SecuROM-free PE (overwritten if it exists). |
| `--oep <OEP>` | Override the derived OEP, as a hex RVA (`0x` prefix optional, e.g. `0x5ee71c`). Skips the stub walker entirely, so a wrong value is accepted as given. |
| `--securom-section <NAME>` | Extra section name to treat as SecuROM's (repeatable). **Extends** the built-in list; matching is case-insensitive. |
| `--large-address-aware` | Also set `IMAGE_FILE_LARGE_ADDRESS_AWARE` (`0x0020`) in `FileHeader.Characteristics`. |
| `-h, --help` / `-V, --version` | Print help / version. |

The OEP is derived automatically:

```bash
securom_unwrap mercs2-decrypted.exe mercs2-securom-free.exe
```

On success it prints the new and original entry (`OEP : 0x… (was 0x…)`), the IAT directory range, one line per kept import DLL with its thunk count, the dropped SecuROM DLLs, and the output path and size.

Override the OEP when the stub walker does not match your build, name extra SecuROM sections, or set the large-address-aware bit:

```bash
securom_unwrap in.exe out.exe --oep 0x5ee71c
securom_unwrap in.exe out.exe --securom-section .myprot
securom_unwrap in.exe out.exe --large-address-aware
```

Every error is printed to stderr as `error: …` and the process exits non-zero. A full failure-mode table is in `docs/cli/securom_unwrap.md` in the code repo.

### As a library

The whole transform is one call returning the new bytes plus a `Report`:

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

- **`unwrap(data: &[u8], opts: &Options) -> Result<(Vec<u8>, Report)>`** — the entire transform. Purely in-place header/directory edits (entry point, import & IAT data directories, checksum, import-table truncation, and with `large_address_aware` the one characteristic bit), so the output keeps the input's section layout byte-for-byte.
- **`derive_oep(pe: &Pe) -> Result<u32>`** — follows the loader stub with a hand-rolled opcode walker (no disassembler) until it lands on the `call;jmp` `WinMainCRTStartup` signature.
- **`Pe<'a>`** — a read-only PE32 view: `parse`, `data`, `rva_to_off`, `section_of`, `data_dir`, and the public header fields `machine` (`FileHeader.Machine`), `timestamp`, `characteristics`, `image_base`, `entry`, `section_alignment`, `file_alignment`, `size_of_headers`, `sections`.
- **`Section`** — `name`, `vaddr`, `vsize`, `raw_ptr`, `raw_size`, `characteristics` (`IMAGE_SECTION_HEADER.Characteristics`).
- **`Options`** — `oep: Option<u32>` (override; else derived), `securom_sections: Vec<String>` (defaults to `DEFAULT_SECUROM_SECTIONS`), `large_address_aware: bool` (default `false`).
- **`Report`** — `original_entry`, `oep`, `kept`/`dropped` (`Vec<ImportEntry>`: `dll`, `thunk_count`, `first_thunk`, `is_securom`), `iat_rva`, `iat_size`.
- **`DEFAULT_SECUROM_SECTIONS`** — `["stext", "sitext", "srdata", "sdata", "sidata", ".securom", "reloaded"]` (matched case-insensitively).
- **`IMAGE_FILE_LARGE_ADDRESS_AWARE`** — `0x0020`.
- **`Error`** — `NotPe`, `Truncated`, `NoImportDir`, `OepNotFound`, `ImportsNotPrefix`.

## Key concepts / gotchas

- **PE32 only.** The parser rejects anything without `MZ` / `PE\0\0` / optional-header magic `0x10b`. This targets the 32-bit Mercenaries 2 build; a 64-bit image is `Error::NotPe`.
- **Input must already be decrypted.** The crate does not decrypt SecuROM sections. SecuROM sections are *kept* — they hold real spliced game code — only their *import descriptors* are dropped.
- **A SecuROM import descriptor is identified by where its First Thunk (IAT) lives**, not by DLL name: if the thunk array sits inside a section named in `securom_sections`, the descriptor is dropped. The section stays in the output regardless.
- **Game imports must form a leading prefix.** The transform truncates the descriptor array after the last game import, so it requires all kept (game) descriptors to come first and all SecuROM ones to follow. If they are interleaved, a blind truncation would drop real imports, so it fails with `Error::ImportsNotPrefix`. A `--securom-section` that matches a section the game genuinely imports through can cause this.
- **The import terminator can live past end-of-file.** SecuROM's terminator descriptor may sit in a section's zero-padded virtual tail (raw size < virtual size), i.e. past the file's actual bytes. The descriptor walk treats "would read past the buffer" as the end of the array, which is why `rva_to_off` maps by `vsize.max(raw_size)`.
- **CheckSum is zeroed** so the Windows loader skips checksum validation on the rewritten image.
- **`--large-address-aware` changes exactly one field.** It ORs `0x0020` into `FileHeader.Characteristics`; a unit test checks the output differs from the default run only at that offset. Without the flag, `Characteristics` is left alone.
- **OEP walker and its override.** `derive_oep` single-steps a short, linear stub via a fixed opcode table (`mov`/`push`/`call`/`nop`/`jmp` short & near, etc.), capped at 64 steps, and stops on the `call;jmp` CRT-start signature. Any opcode it does not know, or a stub longer/twistier than expected, returns `Error::OepNotFound` — pass `--oep` to override. If the entry already points at the CRT-start signature, it is returned unchanged (already clean).

## See also

- [dlc_port](dlc_port), [havok_extract](havok_extract), [destruction_extract](destruction_extract) — sibling Porting & Extraction tools
- [mercs2_mod_runtime](mercs2_mod_runtime) — the runtime mods load into the game process
- [Xbox-to-PC-Porting](Xbox-to-PC-Porting) — broader PC-porting context
- [Getting-Started](Getting-Started), [Architecture](Architecture), [Home](Home)
