# ps3_dlc_crypt

The PS3 "Blow It Up Again" DLC decrypt chain as a command-line tool: unpack a PSN `.pkg`, decrypt its NPDRM `.EDAT` to the big-endian `SCFF` WAD inside, decrypt a SCE SELF to an ELF, and recover or check a title klicensee.

**Kind:** binary (single `ps3_dlc_crypt` CLI, no library target; `publish = false`). **Depends on:** [mercs2_formats](mercs2_formats) (`ps3_pkg`, `ps3_edat`, `ps3_self`, `ps3_klic`, `ps3_keys`, over the AES / CMAC primitives in `ps3_crypto`) and `clap` (derive CLI).

## What it is / why it exists

The PS3 edition of the DLC ships as a PSN package whose content is an NPDRM-encrypted EDAT; the payload inside is a big-endian `SCFF` FFCS archive, the same format the Xbox 360 route yields. Decrypting the EDAT needs the title's klicensee, which is recovered from the v1.03 patch's `EBOOT.BIN`. `ps3_dlc_crypt` exposes each step of that chain as a subcommand. All logic lives in `mercs2_formats::ps3_*`; this crate is the front end. It reads external `.pkg` / `.edat` / EBOOT files only and needs no `vz.wad`.

```
PSN .pkg ──pkg-unpack──▶ DLC01.EDAT ──edat-decrypt──▶ inner WAD (big-endian SCFF)
   │                                        ▲
   │ (v1.03 update .pkg)                    │ title klicensee
   ▼                                        │
patch EBOOT.BIN ──unself --npdrm──▶ ELF ──klic-scan──▶ klicensee
```

The crate's README and module doc name it the Rust replacement of four reference Python scripts (`ps3_pkg_unpack.py`, `edat_decrypt.py`, `unself_decrypt.py`, `klic_scan_{cpu,gpu}.py`).

## Where it fits

A **Porting & Extraction** tool. [dlc_port](dlc_port) does not need it to read the PS3 DLC: `mercs2_formats::dlc_stfs::load_stfs_or_doh_with_streams` recognises a PS3 `.pkg`, takes its one `.EDAT`, decrypts it with `ps3_keys::dlc01_klicensee()` and collects its `.PWS` files, all in process. `ps3_dlc_crypt` is for running a step on its own — listing a package, writing the decrypted `SCFF` to disk (which `dlc_port --x360-stfs` also accepts), decrypting an executable, or reproducing the klicensee recovery.

## Usage

```
ps3_dlc_crypt <COMMAND> [OPTIONS]
```

| Command | Options | Does |
| --- | --- | --- |
| `pkg-unpack` | `--pkg <FILE>` [`--out <DIR>`] | Parse and AES-128-CTR-decrypt a retail PSN `.pkg`. Prints `content_id`, revision, type and the entry table; with `--out`, extracts every entry under that directory. |
| `edat-decrypt` | `--edat <FILE>` `--out <FILE>` [`--klic <HEX32>`] | Decrypt an NPDRM EDAT to its payload. Without `--klic` it uses the recovered DLC01 klicensee (`ps3_keys::dlc01_klicensee`). |
| `unself` | `--self <FILE>` `--out <FILE>` [`--npdrm`] | Decrypt a SCE SELF to a PPC64 ELF, with the disc APP keyset, or the NPDRM keyset with `--npdrm` (the v1.03 patch `EBOOT.BIN`). |
| `klic-scan` | `--edat <FILE>` (`--bin <FILE>` \| `--check <HEX32>`) | Slide the AES-CMAC klicensee check over a binary (e.g. a decrypted EBOOT), validated against the EDAT's header; with `--check`, validate one candidate instead. `--bin` is required unless `--check` is given. |

```bash
# List the package
cargo run -p ps3_dlc_crypt -- pkg-unpack --pkg MERCS2WIFDLC01NA.pkg

# Package -> EDAT -> big-endian WAD
cargo run -p ps3_dlc_crypt -- pkg-unpack   --pkg DLC.pkg --out ./out
cargo run -p ps3_dlc_crypt -- edat-decrypt --edat ./out/USRDIR/DLC/DLC01/DLC01.EDAT --out dlc01.wad

# Recover the klicensee from the v1.03 patch EBOOT
cargo run -p ps3_dlc_crypt -- unself    --self patch/USRDIR/EBOOT.BIN --out eboot.elf --npdrm
cargo run -p ps3_dlc_crypt -- klic-scan --edat DLC01.EDAT --bin eboot.elf
# -> FOUND off=0x... klic=...
```

Every failure prints `ps3_dlc_crypt: error: <message>` and exits non-zero.

## Key concepts / gotchas

- **`edat-decrypt` checks the payload's magic.** It writes the payload first, then prints the magic (`SCFF` big-endian FFCS WAD, `FFCS` little-endian WAD, `segs`/`sges` block, or unknown) and fails with `payload magic is not a WAD — wrong klicensee?` unless it is `SCFF` or `FFCS` — the file is on disk even when the run fails.
- **`--klic` and `--check` take 32 hex characters**; a leading `0x` is stripped. Anything else is an error.
- **`unself` refuses an output that is not a PPC64 ELF64** (`ps3_self::is_ppc64_elf`), after writing it: the wrong keyset (`--npdrm` or not) is the usual cause.
- **`klic-scan` reads the EDAT's validation header** and scans the whole `--bin` file; no hit is an error naming the file and the byte count scanned. Every hit prints `FOUND off=0x<offset> klic=<hex>`. `--check` prints `VALID` or `no match` and fails on no match.
- **`pkg-unpack` without `--out` only lists.** Directory entries are created; a file entry with no bytes is an error.
- **Keys.** The public package, EDAT, NPDRM and appldr constants are in `mercs2_formats::ps3_keys` (its source notes their provenance); the one title-specific value is the DLC01 klicensee returned by `ps3_keys::dlc01_klicensee()`.
- **Tests live with the logic.** The AES / CMAC primitives in `mercs2_formats::ps3_crypto` carry known-answer tests (`cargo test -p mercs2_formats --lib ps3`); this crate has none of its own.

## See also

- [dlc_port](dlc_port) — ports the decrypted DLC (or the `.pkg` directly) to PC form
- [mercs2_formats](mercs2_formats) — the `ps3_*` modules this CLI drives
- [Xbox-to-PC-Porting](Xbox-to-PC-Porting) — the console-to-PC pipeline
- [securom_unwrap](securom_unwrap), [havok_extract](havok_extract), [destruction_extract](destruction_extract) — sibling Porting & Extraction tools
