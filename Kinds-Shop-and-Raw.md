# Shop and raw kinds

Two kinds that sit at opposite ends of the format. `add_shop_item` is the most structured: a
purchasable item described field by field and lowered to Lua rows the linker composes across the
installed set. `raw` is the open lower bound: opaque bytes plus a declared blast radius, for
anything no typed kind expresses. For the full list of kinds see
[Contribution-Kinds](Contribution-Kinds); for where contributions sit in a manifest see
[Shipment-Authoring](Shipment-Authoring).

---

## add_shop_item

**Script, composed.** A purchasable item added to one or more faction shops. It ships no WAD block
of its own: it lowers to **appends** onto the game's catalog scripts, which `qm link` concatenates
across the installed set and compiles once — never a block replacement, which would be last-wins
and silently drop a second shop mod. Shop items from many Shipments compose.

The shop reads two disjoint catalogs, with different schemas:

- `catalog: support` appends a `tSupportData[<id>]` row to `mrxsupportdata`: an `oSupport`
  behaviour built as `<module>:Create()` plus the optional `SetCargo` / `SetDeliveryVehicle`
  setters, and `sName`, `sDescription`, `sIcon`, `nMaxStock`, `nCashCost`, `nFuelCost`, `sType`,
  `tUnlockStatus`.
- `catalog: equipment` appends a `_tEquipment[<id>]` row to `wifequipmentdata`: `sName`,
  `sDescription`, `sTexture`, `nType`, `nCost`.

Either way, one reward row per listed vendor is appended to `mrxrewarddata`
(`_tRewards["<id>Reward_<Faction>"] = { sFactionId = "<Faction>", tSupport | tEquipment = { { "<id>", "<Faction>" } } }`),
because `MrxShop.Open` reads the shop's items from the reward rows of its faction
(`GetAllPotentialShopItems(<faction>)`).

What the item depends on is yours to supply: a `name` / `description` written as a
`[stringdb token]` needs a companion
[add_stringdb_keys or edit_stringdb](Kinds-Strings-and-Language) (an unresolved token renders raw);
`icon` is an atlas key the game already has; a support `behaviour.cargo` names a spawnable template
that must already exist.

| field | required | default | meaning |
|---|---|---|---|
| `id` | yes | | Catalog id: the `tSupportData` / `_tEquipment` key and the reward id. |
| `name` | yes | | `sName` — a stringdb token (`[vehicle.m1a1]`) or a literal. |
| `description` | no | `""` | `sDescription` — token or literal. |
| `icon` | yes | | `sIcon` (support) / `sTexture` (equipment) — an atlas key. |
| `shops` | yes | | The vendor shops ([ShopVendor](#shopvendor)), one reward row each. |
| `catalog` | no | `support` | `support` or `equipment`. |
| `type` | no | `Supply` is emitted | `sType`, support catalog ([ShopItemType](#shopitemtype)). The store's icon map and the reward markup key on it. |
| `cash_cost` | no | `0` | `nCashCost` (support) / `nCost` (equipment). |
| `fuel_cost` | no | `0` | `nFuelCost`, support only. |
| `max_stock` | no | `99` | `nMaxStock`, support only. `mrxsupportdata.Init` sets `nMaxStock` to `_kMaxStock` (99) on every row present when it runs that has both an `oSupport` and an `nMaxStock`, which an appended row is; a `behaviour.script` row, inserted later, keeps `max_stock` clamped to 99. |
| `unlocked` | no | `false` | `true` emits `tUnlockStatus = { <Faction> = 1, … }` for every listed vendor; `false` emits `{}`. Eva's PMC shop does not sell a locked item; the five outpost vendors do. |
| `behaviour` | support: yes | | The `oSupport` behaviour ([ShopBehaviour](#shopbehaviour)). `qm build` refuses a support item without one. Omit for equipment. |
| `equipment_type` | equipment: yes | | `fuel_tank` (`knTypeFuelTank`) or `grappling_hook` (`knTypeGrapplingHook`) — the only equipment types the shop inserts. `qm build` refuses an equipment item without one. Omit for support. |
| `levels` | no | `[vz]` | Where the item is sold: `vz` is the main campaign; any other entry names an installed Shipment's [add_level](Kinds-World#add_level). |

**Levels.** Each level runs its own worldentity, so `behaviour.cargo` and
`behaviour.delivery_vehicle` must name a template of the worldentity of every listed level: the
campaign's, with every `level: vz` template, or the custom level's own. A template added with a
`level: vz` row is in the campaign only. `qm link` refuses the set, naming the item, the level and
the template, when a listed level's worldentity has no such template, when an entry names no
installed level, or when `levels` is empty. A novel behaviour (`behaviour.script`) mints its module
in every level; its row goes into the loader of each listed level.

### ShopVendor

The runtime faction key is Capitalized and matched by exact string; the manifest spelling is
lowercase and the build emits the Capitalized key.

| `shops` entry | faction key | shop |
|---|---|---|
| `all` | `All` | outpost vendor |
| `chi` | `Chi` | outpost vendor |
| `gur` | `Gur` | outpost vendor |
| `oil` | `Oil` | outpost vendor |
| `pir` | `Pir` | outpost vendor |
| `pmc` | `Pmc` | Eva's custom-vehicle shop |

Eva's shop obscures locked items and forces the price scale to 1.0; the outpost vendors scale the
price by reputation and still sell a locked item.

### ShopItemType

`airstrike`, `supply`, `light`, `heavy`, `civilian`, `boat`, `heli` — emitted as `Airstrike`,
`Supply`, `Light`, `Heavy`, `Civilian`, `Boat`, `Heli`. A closed set: a value outside it would get a
nil icon and no reward markup.

### ShopBehaviour

| field | required | meaning |
|---|---|---|
| `module` | yes | The `MrxSupport` subclass: `<module>:Create()` builds the `oSupport`. Without `script`, a module the game already ships and has loaded (`mrxcratedelivery`). |
| `cargo` | no | Emits `oSupport:SetCargo(<cargo>)`. |
| `delivery_vehicle` | no | Emits `oSupport:SetDeliveryVehicle(<delivery_vehicle>)`. |
| `script` | no | `src/`-relative Lua source of a **new** `MrxSupport` subclass named `module`. Support catalog only. |

With `script`, the item takes another route: the linker mints the source as a new `scripts_vz`
script named `module`, and the catalog and reward rows are not appended to the catalog scripts but
baked into the Quartermaster-owned loader `qm_modloader` (a load-time append would run
`module:Create()` while the new global is still `nil`). `qm_modloader` imports the module, and at
qm's `world.begin` hook — when player-visible gameplay first starts in a world — inserts the rows
under the Shipment that declared them, once per Lua VM: it builds the `oSupport`, calls
`SetSupportName(<id>)`, writes the `tSupportData` row with `nMaxStock` clamped to 99, applies the
item's saved unlock status and stock, writes one reward row per vendor and clears
`MrxRewardData.gtAllSupport`, the per-faction list cache. The item is at every vendor in `shops`
from then; Lua that reads the catalog during the world load does not see it (M0310). An error in
the registration stops the game with a message naming the Shipment.

The novel module is a script name the Shipment mints: two Shipments minting one module, or one
minting it and another an `add_script` of that name, conflict. Items of one Shipment that name the
same `module` and `script` mint it once.

```yaml
# A support item at Eva's shop and the Guerrilla vendor.
- kind: add_shop_item
  id: mysupplycrate
  name: "[MyMod.CrateName]"
  description: "[MyMod.CrateDesc]"
  icon: supplies_PMC_crate
  shops: [pmc, gur]
  catalog: support
  type: supply
  cash_cost: 5000
  fuel_cost: 40
  unlocked: true
  behaviour:
    module: mrxcratedelivery
    cargo: Supply Drop (Fiona)

# An equipment item at Eva's shop.
- kind: add_shop_item
  id: mygrapple
  name: "[weapon.grapple]"
  icon: weapons_grappling
  shops: [pmc]
  catalog: equipment
  equipment_type: grappling_hook
  cash_cost: 1000
  unlocked: true
```

**Lint:** for a `behaviour.script` item: `M0310` (warning) — its rows exist from `world.begin`, not
during the world load; `M0197` (error) — `module` is `qm_modloader`, `qm_shell_modloader`, or the
name of an `add_script` of the Shipment, and, with the game, the name of a script row of `vz.wad` or
of a game WAD beside it (`shell.wad`, `Loading.wad`, the language WADs). The build refuses a support
item without `behaviour`, an equipment item without `equipment_type`, and a `behaviour.script` on an
equipment item.

**When:** selling something new — a supply drop, a vehicle delivery, a fuel tank or grapple — at
one or more shops.

---

## raw

**The open lower bound.** Opaque payload plus a **declared blast radius**, so the linter and the
conflict system can reason about a Shipment without understanding its bytes. It is the one kind
with no encoder behind it, so the lowering checks everything structural it can and refuses rather
than warns, and its claims fail closed: every `touches` entry is an exclusive claim, so a second
Shipment touching the same asset is a hard conflict whatever it does.

Only the Data layer lowers. `target_layer: script` is refused (a finished script block would erase
every other Shipment's Lua; use [patch_lua](Kinds-Script#patch_lua)), `code` is refused (`raw` has
no destination field; use [native_hook](Kinds-Code-and-Runtime#native_hook)), and `runtime` is
refused (the layer has no artifact).

For `data`, the payload is one **decompressed** patch block:
`[u32 count][count × 16-byte rows (name_hash, type_hash, field_c, chunk_size)][containers…]`.
`qm build` refuses a payload that starts with `sges` (a compressed block — the builder compresses
it) or `UCFX` (a bare container with no entry table), one whose declared count is not honoured or
whose containers do not fit, and one that fails the structural checks the engine's own reader
makes. The declared `touches` must equal the payload's entry name hashes **exactly**, in both
directions: a claimed hash the payload does not carry would mint an ASET row pointing at nothing,
and a carried asset left unclaimed would get no row and be invisible to the conflict system. Each
entry's ASET type id comes from its type hash (one of the retail census's types), never from the
author, and the rows are primary with sentinel LOD rungs. The block ships at
`blocks\VZ\mod_<first entry hash>.block`.

Effects, the `worldentity`, the `fxdict` and the `vfx` atlas are refused in a `raw` payload: they
ship through the merged kinds in [Kinds-Shaders-and-FX](Kinds-Shaders-and-FX) and
`replace_texture`, which `qm link` merges across the set.

| field | required | meaning |
|---|---|---|
| `description` | no | Human note, printed in the build log. |
| `payload` | yes | `src/`-relative opaque bytes. |
| `target_layer` | yes | `data` \| `script` \| `code` \| `runtime`. Only `data` lowers. |
| `touches` | yes | The declared blast radius: asset names, or bare `0xHHHHHHHH` hashes where no name is known. |

```yaml
- kind: raw
  description: "hand-built block carrying one model"
  payload: src/block.bin
  target_layer: data
  touches: [my_hand_built_model]
```

**Lint:** `M0150` — `touches` is empty. `M0262` — the payload carries an effect or the
`worldentity`. `M0308` — the payload carries the `fxdict` or the `vfx` atlas. `M0130` (warning,
with a name table) — a bare hash in `touches` whose name is known.

**When:** an asset no typed kind expresses, when you can build its block yourself. Reach for a
typed kind first: each has an encoder and checks that `raw` cannot have, and `raw`'s exclusive
claims keep it from sharing an asset with any other Shipment.

---

## See also

- [Contribution-Kinds](Contribution-Kinds) — every kind, by layer
- [Kinds-Script](Kinds-Script) — the Script-layer kinds, `patch_lua` among them
- [Kinds-Strings-and-Language](Kinds-Strings-and-Language) — the string keys a shop item names
- [Quartermaster-Workflow](Quartermaster-Workflow) — `qm lint`, `qm build`, `qm link`
- [mercs2_quartermaster](mercs2_quartermaster) — composition and the blast radius
