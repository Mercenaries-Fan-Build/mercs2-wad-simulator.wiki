# String and language kinds

The kinds that change the game's text: edit the text of keys a string table ships, add new keys,
rewrite entries by the text the player sees, and add a whole new language. The first three write to
a shipped string table (`stringdb`) and share one lowering, so they apply to a table together and in
order; `add_language` ships a new base WAD of its own. Every kind is listed in
[Contribution-Kinds](Contribution-Kinds); where contributions sit in a manifest is
[Shipment-Authoring](Shipment-Authoring).

**How the table kinds lower.** `qm build` needs the game stack for them. For each table a Shipment
writes to, it reads the shipped table once, applies every `edit_stringdb`, `add_stringdb_keys` and
`replace_stringdb_text` of the Shipment on that table in contribution order — each seeing the
earlier ones' changes — and ships the result as one single-asset block
`blocks\VZ\mod_<table hash>.block` with one primary stringdb ASET row (type id 7). The string heap is
rebuilt and the descriptors repointed, so new text may be any length. A file that declares nothing is
refused.

**How they compose.** `qm link` merges every installed Shipment's writes to one table into one
link-owned copy at that same block path, in the set's load order: key writes by key hash, text
replacements against the table as merged so far, the later write winning. At link time a key write
is an upsert (the existence rules below are the per-Shipment build's). Any number of Shipments may
write one table.

**The strings file** (`edit_stringdb`, `add_stringdb_keys`, `add_language`) is line-oriented, not
YAML, because UI text routinely carries `:`, `%s` and quotes:

| line | meaning |
|---|---|
| `[Bracket.Key] = text` | Set the key `Bracket.Key`. The key is hashed by the name inside the brackets, `pandemic_hash_m2("Bracket.Key")`, which is how the game's tables are keyed. |
| `[Bracket.Key]: text` | The same; `:` and `=` are both separators. |
| `0xHHHHHHHH = text` | The key whose hash is this value — for a key known only from a dump. `[0xHHHHHHHH] = text` is the same key. |
| `# …` | Comment. |
| blank | Skipped. |

A line that starts with anything other than `[` or a bare `0x` hash is refused, as is a `[` with no
`]`. The text is everything after the separator, trimmed at both ends. When a file sets one key
twice, the later line wins.

---

## edit_stringdb

**Data, same-hash.** Changes the text of keys a shipped string table already has.

In a Shipment's own build every key must already be in the table as edited so far; an unknown key is
refused, because the engine would simply miss it ("To add a key, use add_stringdb_keys"). See the
lowering and composition above.

| field | required | meaning |
|---|---|---|
| `target` | yes | The string table asset: `english`, `french`, `english_dlc01`, … |
| `strings` | yes | `src/`-relative strings file. |

```yaml
- kind: edit_stringdb
  target: english
  strings: src/strings/english_edits.txt
```

```text
# src/strings/english_edits.txt
[Generic.ShopItem] = Shop item (QM showcase)
0x2CE25EC7 = All
```

**Lint:** `M0191` (warning) — `target` is one of the language tables the game serves from both
`shell.wad` (front end) and `vz.wad` (gameplay): `english`, `french`, `german`, `italian`,
`spanish`, `japanese`. One overlay reaches one mount point, so a shared UI string edited here may
show in only one of them.

**When:** fixing or rewording in-game text whose key you know.

---

## add_stringdb_keys

**Data, same-hash.** Adds keys a shipped string table does not have — the names a mod introduces for
its own missions, shop items, outfits or prompts, so a widget that renders `[MyMod.Title]` finds
text.

In a Shipment's own build every key must be absent from the table as edited so far; a key that
exists is refused ("use edit_stringdb to overwrite"). Changing an existing key and adding a new one
are two contributions. See the lowering and composition above.

| field | required | meaning |
|---|---|---|
| `target` | yes | The string table asset. |
| `strings` | yes | `src/`-relative strings file, in the format above. |

```yaml
- kind: add_stringdb_keys
  target: english
  strings: src/strings/english_add.txt
```

```text
# src/strings/english_add.txt
[QmShowcase.ShopName] = QM Showcase Crate
[QmShowcase.ShopDesc] = A supply crate added by the qm-showcase Shipment.
```

**Lint:** no kind-specific rule.

**When:** a mod names something the game has no text for.

---

## replace_stringdb_text

**Data, same-hash.** Rewrites every entry whose current text is exactly a given string — for a fix
reported by what the player sees rather than by key.

Each pair replaces the text of every entry whose whole text equals `old`; an entry that merely
contains `old` is untouched. A pair whose `old` matches no entry is refused, naming the Shipment, the
table and the text — in a Shipment's own build and in `qm link` alike, where the match runs against
the table as merged so far (the base plus every earlier write in load order). See the lowering and
composition above.

| field | required | meaning |
|---|---|---|
| `target` | yes | The string table asset. |
| `pairs` | yes | `src/`-relative pairs file (below). |

**The pairs file:**

| line | meaning |
|---|---|
| `old<TAB>new` | Exactly one tab between the old text and the new. Nothing is trimmed or unescaped: spaces and `:` are part of the text. |
| `#…` | Comment, when `#` is the line's first character. |
| blank or whitespace-only | Skipped. |

A trailing `\r` (a CRLF file) is not part of the text. A line with no tab, more than one tab, or an
empty `old` is refused, naming the file and line.

```yaml
- kind: replace_stringdb_text
  target: english
  pairs: src/strings/english_pairs.txt
```

```text
# src/strings/english_pairs.txt
Current Mission	Current Mission (QM)
```

**Lint:** no kind-specific rule.

**When:** a typo or wording fix where you know the text but not the key.

---

## add_language

**Data, new base WAD.** Adds a language the game never shipped: a new `.\Data\<name>.wad` carrying
that language's string table, fonts and voice-over tables.

This is the one kind that writes a base WAD into `data/` rather than an overlay, because the engine
opens a language's WAD by the language's name. The write can only add: `name` must be a lowercase
`[a-z0-9_]` token and must not be the name of a WAD the game ships (`vz`, `shell`, `loading`,
`english`, `french`, `german`, `italian`, `spanish`, `japanese`, `russian`); the build refuses both
whatever lint says. `add_language` ships the content; selecting the language in game is not part of
it.

The build needs the game stack, and opens `English.wad` beside `vz.wad`. It writes
`_build/data/<name>.wad` with:

- `blocks\<name>\<name>.block` — the `base` table forked, the strings file applied, under
  `pandemic_hash_m2(name)`; with the fonts `<name>_18` and `<name>_20` forked from `<base>_18` /
  `<base>_20` (their one `MTRL` atlas reference repointed) and the atlases `<base>_18_main` /
  `<base>_20_main` copied as `<name>_18_main` / `<name>_20_main`. The fonts and atlases are read from
  `vz.wad`'s stack and `shell.wad`, and must be identical wherever both carry them;
- `blocks\<name>\vo_<hash>.block`, one per entry — every soundbank, sounddb and wavebank of
  `English.wad`, re-keyed from `<bank>.english` to `<bank>.<name>`, the name retail Lua loads a
  `vo_*` bank under for a language.

The placement record (`placement.json`) lists the WAD with destination `data_wad`, its path and
`display`, and a stream copy of `data/Audios/vo_stream.english.pws` to
`data/Audios/vo_stream.<name>.pws`, which the deploy step makes; the record carries the sha256 of the
source as the build read it.

Every key in the strings file must exist in the base table — the new language is a translation of
it, and keys left out keep the base text. A strings file with no lines is refused. Two Shipments
adding the same language name conflict.

| field | required | meaning |
|---|---|---|
| `name` | yes | The language name: the WAD's file name (`.\Data\<name>.wad`) and the string table's name. Lowercase `[a-z0-9_]`, not a shipped WAD's name. |
| `display` | yes | The label a language selector shows. Recorded in the placement record; not written into the WAD. |
| `strings` | yes | `src/`-relative strings file, in the format above, translating keys of `base`. |
| `base` | no | The shipped string table to fork. Default `english`. |

```yaml
- kind: add_language
  name: polski
  display: Polski
  strings: src/strings/polski.txt
  base: english
```

**Lint:** `M0200` (error) — `name` is not a lowercase `[a-z0-9_]` token, or is a shipped WAD's name.
`M0219` (needs the game, error) — `base` has no `<base>_18` / `<base>_20` font or
`<base>_18_main` / `<base>_20_main` atlas to fork.

**When:** shipping a translation into a language the game does not have.

---

## See also

- [Contribution-Kinds](Contribution-Kinds) — every kind, by family
- [Kinds-Shop-and-Raw](Kinds-Shop-and-Raw) — shop items, whose `[token]` names usually need an `add_stringdb_keys`
- [Shipment-Authoring](Shipment-Authoring) — the manifest and `src/` around these contributions
- [Quartermaster-Workflow](Quartermaster-Workflow) — building, `qm link`, and the exit-code contract
- [mercs2_quartermaster](mercs2_quartermaster) — the crate that owns the format
- [mercs2_formats](mercs2_formats) — the `stringdb` codec
