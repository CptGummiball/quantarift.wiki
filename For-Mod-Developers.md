# For Mod Developers

API version **1** · package `dev.cptgummiball.quantarift.api` · mod id `quantarift`

**Most mods need nothing from this page.** QuantaRift uses the standard interfaces of the loader for items, fluids and
energy, and Pipster's gas API for gases, so pipes, cables and storage of other mods simply connect. Materials are
found through the common `c:` tags. This page is for data packs that add materials, and for mods that want to read a
Rift Complex.

## No Java API

QuantaRift has **no Java API for other mods** at the moment. The API package contains only the class `QuantaRiftApi`
with two constants: `API_VERSION` (1) and `MOD_ID` (`"quantarift"`). There are no registration, query or event
methods. Other mods work with QuantaRift through:

* the standard loader interfaces of its ports (below),
* data pack resource families (below),
* the read-only CC: Tweaked peripheral (see [Integrations](Integrations#cc-tweaked)).

QuantaRift has **no own transport API** either. Only gases use Pipster's gas API, because neither loader has a gas
interface.

## Interfaces (Minecraft 1.21.1)

Only the ports of the plants expose interfaces: the item, fluid and gas output ports of the Matter Receiving Facility
and the energy ports of the Power Injection Array.

| Resource | Fabric | NeoForge |
|---|---|---|
| Items (output) | `ItemStorage.SIDED` | `Capabilities.ItemHandler.BLOCK` |
| Fluids (output) | `FluidStorage.SIDED`, droplets; only whole mB (81 droplets) are moved | `Capabilities.FluidHandler.BLOCK`, mB |
| Energy (input) | Team Reborn Energy `EnergyStorage.SIDED` (bundled as jar-in-jar) | `Capabilities.EnergyStorage.BLOCK` (FE) |
| Gas (output) | Pipster `GasHandler` via `BlockApiLookup` id `pipster:gas_handler` | Pipster `GasHandler` via `BlockCapability.createSided` id `pipster:gas_handler` |

Other Minecraft versions are not documented here yet. See [Supported Versions](Supported-Versions).

## Conventions

* **Directions:** output ports only give out; they never accept insertion. Energy ports only take in (up to
  `energy.portMaxInputPerTick` FE per tick, see [Configuration](Configuration)) and never give energy out.
* **Exact extraction:** a port removes exactly what a pipe takes, and only the exact resource that was asked for.
* **Simulation:** simulations never change anything. On Fabric every change takes part in the transaction; an aborted
  transfer moves nothing.
* **Loaded parts only:** a port works only while its plant is formed and linked, and while the Rift Gate and every
  linked plant are loaded. QuantaRift never loads chunks.
* **Units:** items are counted in items, fluids in mB. Gases are counted in the unit the gas declares in Pipster;
  QuantaRift's own gases use mB.
* **Gases:** `quantarift:argon`, `quantarift:neon`, `quantarift:xenon`, `quantarift:helium_3`,
  `quantarift:phase_plasma`, registered in Pipster's `GasRegistry`.
* **Mekanism chemicals** are not supported.

## Data packs – resource families

Everything a virtual dimension can hold comes from resource families. A family is one material (for example "tin")
with its weights, amounts and rates; QuantaRift then finds an item, fluid or gas of an installed mod for it.

**Location:** `data/<namespace>/quantarift/resource_family/<name>.json`, id `<namespace>:<name>`.

Files are read with the other data pack files (at server start and on `/reload`). A broken file is logged and skipped;
the rest still loads. Unknown keys are rejected, so a typo never changes balance silently. After a reload, run
`/quantarift resources` (operators) to see which families resolve and which stay disabled – see [Commands](Commands).

| Key | Required | Meaning |
|---|---|---|
| `class` | yes | `item`, `fluid` or `gas` |
| `preferred` | one of `preferred` / `sources` | id tried first |
| `sources` | one of `preferred` / `sources` | ids or `#tags`, tried in order |
| `color` | no (default `#A0A0A0`) | colour in the live scene, `#RRGGBB` or `#AARRGGBB` |
| `weights` | yes | roll weight per archetype: `metallic`, `volcanic`, `atmospheric`, `oceanic`, `crystalline`, `anomaly` |
| `amount` | yes | `[min, max]` initial amount of a deposit (items or mB) |
| `types` | no | weights of the deposit types `finite`, `regenerative`, `abundant` |
| `min_phase` | no (default 0) | lowest phase at which the family occurs |
| `base_rate` | no (default 1.0) | units per second of one job at rate ×1 |
| `value` | no (default 1) | factor on the energy per extracted unit (for example diamond 8, netherite scrap 30) |

**Resolution:** the `preferred` id first, then `sources` in order: plain ids as written, tag members sorted with
`minecraft` ids first and then alphabetically. The first id that exists on the server wins. If none exists, the family
is disabled; there is no guessing by name. A material that three mods provide is still one family.

**Gases** have no tags in Pipster, so gas families must name gas ids directly. A gas of another mod is used only when
it is registered in Pipster's gas registry.

**Existing worlds:** a dimension's deposits are fixed as soon as the world interacts with its address (signal locked,
dialed, extraction). Adding or changing a family only affects addresses that have not been touched yet.

QuantaRift ships 30 families in the namespace `quantarift`: amethyst, argon, coal, copper, crude_oil, diamond,
echo_shard, emerald, glowstone, gold, helium_3, iron, lapis, lava, lead, neon, netherite_scrap, nickel, osmium,
phase_plasma, prismarine, quartz, redstone, rift_crystal, silver, tin, uranium, water, xenon, zinc. A data pack file
with the same path replaces a shipped one.

Shipped example – `data/quantarift/quantarift/resource_family/diamond.json`:

```json
{
  "class": "item",
  "preferred": "minecraft:diamond",
  "sources": [
    "#c:gems/diamond"
  ],
  "color": "#5FE3DC",
  "weights": {
    "crystalline": 6,
    "volcanic": 3,
    "metallic": 2
  },
  "amount": [
    180,
    900
  ],
  "types": {
    "finite": 8,
    "regenerative": 1
  },
  "min_phase": 1,
  "base_rate": 0.2,
  "value": 8
}
```

A family that uses only tags is active only when some mod provides those tags, for example sulfur:

```json
{
  "class": "item",
  "sources": ["#c:dusts/sulfur", "#c:gems/sulfur"],
  "color": "#E8D44A",
  "weights": {"volcanic": 14, "anomaly": 2},
  "amount": [1500, 7000],
  "types": {"finite": 5, "regenerative": 2},
  "min_phase": 0,
  "base_rate": 2.5
}
```

See [Dimensions and Resources](Dimensions-and-Resources) for how archetypes, phases and deposits work in play.

## Reading a complex

The CC: Tweaked peripheral `quantarift` on every plant controller gives `getInfo()`, `getJobs()` and `getBuffer()`,
read only. The fields are listed on [Integrations](Integrations#cc-tweaked). Jade shows the same main values.

## Save data

* Everything with an amount lives in one file: `<world>/data/quantarift.dat` (saved data of the Overworld). It holds
  the virtual dimensions, deposits, complexes (energy, buffer, jobs), research and atlas.
* Block entities hold **no amounts**: controllers store owner, complex id, structure state and port list; ports store
  the position of their controller; Command Terminals and Monitors store the linked gate, complex id and page.
* Because deposits and receiver buffers are in the same file, a crash between two saves cannot make an amount exist in
  both places.
* Save format version 1. A file written by a newer version is not loaded; it is kept unchanged and all complexes stay
  offline.
* If a mod that provided a material is removed, its ids are kept as text; such jobs show `resource_unavailable`.

## Stability

`QuantaRiftApi.API_VERSION` changes with every incompatible change of `dev.cptgummiball.quantarift.api`. Everything
else is internal.
