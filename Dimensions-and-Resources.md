# Dimensions and Resources

The dimensions QuantaRift mines are **virtual**. Nothing is generated in your world: no new dimension, no chunks, no
terrain, and nobody is ever teleported anywhere. A dimension is a set of data on the server, worked out from the world
seed and its address. The console's live scene draws it for you from that data.

## Addresses

An address has three axes and a phase, written like `12 / -4 / 300 · Φ3`. You type it as `x y z phase` (for example
for a [focused probe](Exploration-and-Research#focused-probe)).

| Part | Range |
|---|---|
| x, y, z | −1,048,576 to 1,048,575 each |
| phase | 0 to 15; phase 0 is the near layer, higher phases are harder to reach |

* An address has nothing to do with block coordinates in your world.
* The same world seed and address always give the same dimension. Neighbouring addresses have similar dimensions,
  which is what the [sector sweep](Exploration-and-Research#sector-sweep) uses.
* A world keeps its dimensions when the save moves to another server.

### Difficulty

Every address has a **difficulty** of 1 or more. It grows slowly with the distance from `0 / 0 / 0` and strongly with
the phase:

> difficulty = 1 + 0.35 × ln(1 + distance / 64) + 0.18 × phase² / 4

| Address | Difficulty |
|---|---:|
| 0, 0, 0, phase 0 | 1.00 |
| 200, −100, 50, phase 1 | 1.58 |
| 1500, 400, −900, phase 3 | 2.58 |
| 4000, 2000, −3000, phase 6 | 4.18 |
| 9000, −7000, 5000, phase 10 | 7.35 |
| 20000, 15000, −12000, phase 15 | 13.25 |

The difficulty multiplies the energy for dialing, for holding the rift open, for a focused probe and for every
extracted unit (see [Energy](Energy)), and it makes the field harder to hold (below).

### Field stability

The four Stabilization Towers hold the rift open. What they can reach depends on the dimension:

* Each formed tower gives a quarter of the maximum.
* The dimension's own base stability scales it (from about 0.57 at the worst to 1.0 at the best).
* The reach of the towers drops with the difficulty (−5 % per difficulty point above 1, starting from 115 % and capped at
  100 %, never below 40 %). Phase Anchors I and II each add 10 % reach.

If the field ends up below `stability.required` (65 % by default), the rift cannot be held: the complex shuts down
safely with "Field stability …% below the required …%. Safe shutdown." High phases have more phase noise and more
anomaly, both of which lower the base stability.

## Archetypes

Every dimension has an archetype: the strongest of its six main fields. The archetype decides which materials are
common there and how the live scene looks.

| Archetype (console) | Strongest field | Most common families |
|---|---|---|
| Metallic world | metallicity | Iron, Copper, Tin, Gold, Lead, Coal, Nickel |
| Volcanic world | volcanism | Lava, Copper, Gold, Iron, Quartz, Coal, Glowstone, Redstone |
| Atmospheric world | atmosphere | Argon, Neon, Water, Xenon, Helium-3 |
| Oceanic world | hydrosphere | Water, Prismarine, Crude Oil, Lapis Lazuli |
| Crystalline world | crystallinity | Amethyst, Quartz, Lapis Lazuli, Redstone, Diamond, Emerald, Rift Crystal |
| Anomaly | anomaly | Rift Crystal, Phase Plasma, Echo Shards, Glowstone, Uranium, Xenon |

* The archetype counts double when deposits are rolled, but the other fields add their share, so a Metallic world can
  still hold a lava lake.
* Some families only occur from a certain phase on (see the table below).
* The anomaly field grows with the phase, so Anomalies are more frequent in high phases.
* Material samples for the research tree belong to the archetype of the dimension they come from.

## Environment fields

Each dimension has these values. The console shows the temperature and the atmosphere ("… K · atmosphere …%") once
the address is locked; the live scene uses the others for its look.

| Field | Range | Meaning |
|---|---|---|
| metallicity, volcanism, atmosphere, hydrosphere, crystallinity, anomaly | 0 – 1 | the six main fields; the strongest one is the archetype |
| temperature | Kelvin | hotter with volcanism, cooler with hydrosphere |
| gravity | 0.2 – 2.5 g | |
| phase noise | | grows with the phase |
| base stability | 0.05 – 1 | lowered by phase noise and anomaly; see Field stability |

## Deposits

A dimension has 3 to 6 deposits (one more from phase 6 on). Each deposit belongs to one material family.

| Property | Meaning |
|---|---|
| family and class | which material, and whether it is an item, fluid or gas deposit |
| type | Finite deposit, Regenerative deposit, or Abundant, rate-limited (see [Extraction](Extraction#depletion-and-regeneration)) |
| amount | initial reserve in items or mB: the family's range, times a richness roll, times the type (regenerative ×0.6, abundant ×12). Higher phases are richer (+8 % per phase) |
| purity | 0.4 – 1; raises the rate from ×0.94 to ×1.3 |
| depth | items 0.2 – 1, fluids 0.3 – 0.9, gases 0 (atmosphere). Item deposits below 0.45 are worked with the Surface sweep, deeper ones with the Deep core drill |
| rate | units per second of one job at rate ×1: the family's base rate × type (regenerative ×0.8, abundant ×0.45) × purity |

What the console shows depends on your [knowledge](Exploration-and-Research#what-you-know-about-an-address): nothing
before the address is Surveyed, family, position and rate after the survey, and the reserve and the type after the
analysis.

Once you lock, dial or extract at an address, its dimension is **frozen** in the save. Later changes to data packs or
mods do not change its deposits.

## Resource families

Deposits are rolled per **family** (Iron, Copper, Water …), never per item. Three mods that all add copper do not make
copper three times as common.

A family turns into one concrete item, fluid or gas of your installed mods, in this order:

1. its **preferred** id, if that is registered;
2. its **sources** in order: plain ids, then the members of tags (sorted: `minecraft` first, then alphabetically);
3. otherwise the family is disabled: its deposits are shown, but nothing can be extracted from them ("No installed mod
   provides this material (…)").

* There is no guessing by name: only the ids and tags in the family file count.
* Gases count only if [Pipster](https://github.com/CptGummiball/Pipster)'s gas registry knows them. QuantaRift
  registers its own gases there: Argon, Neon, Xenon, Helium-3 and Phase Plasma (in mB).
* A deposit is bound to the concrete material on its first extraction and keeps it (see
  [Extraction](Extraction#when-a-mod-is-removed)).
* Operators can list which families resolve with `/quantarift resources` (see [Commands](Commands)).

### Families shipped with QuantaRift

"From phase" is the lowest phase the family occurs in. Families that only name `c:` tags need a mod that provides
those tags; without one they are disabled.

| Family | Class | Resolves to | From phase | Most common in |
|---|---|---|---:|---|
| Iron | item | `minecraft:raw_iron`, `#c:raw_materials/iron` | 0 | Metallic, Volcanic |
| Copper | item | `minecraft:raw_copper`, `#c:raw_materials/copper` | 0 | Metallic, Volcanic |
| Gold | item | `minecraft:raw_gold`, `#c:raw_materials/gold` | 0 | Metallic, Volcanic, Crystalline |
| Coal | item | `minecraft:coal`, `#c:coal` | 0 | Metallic, Volcanic, Oceanic |
| Redstone | item | `minecraft:redstone`, `#c:dusts/redstone` | 0 | Crystalline, Metallic, Volcanic, Anomaly |
| Lapis Lazuli | item | `minecraft:lapis_lazuli`, `#c:gems/lapis` | 0 | Crystalline, Oceanic |
| Quartz | item | `minecraft:quartz`, `#c:gems/quartz` | 0 | Crystalline, Volcanic |
| Amethyst | item | `minecraft:amethyst_shard`, `#c:gems/amethyst` | 0 | Crystalline, Anomaly |
| Prismarine | item | `minecraft:prismarine_crystals` | 0 | Oceanic, Crystalline |
| Rift Crystal | item | `quantarift:rift_crystal` | 0 | Anomaly, Crystalline |
| Diamond | item | `minecraft:diamond`, `#c:gems/diamond` | 1 | Crystalline, Volcanic |
| Emerald | item | `minecraft:emerald`, `#c:gems/emerald` | 1 | Crystalline |
| Glowstone | item | `minecraft:glowstone_dust`, `#c:dusts/glowstone` | 1 | Volcanic, Anomaly |
| Netherite Scrap | item | `minecraft:netherite_scrap`, `#c:ingots/netherite_scrap` | 3 | Volcanic, Anomaly |
| Echo Shards | item | `minecraft:echo_shard` | 5 | Anomaly only |
| Tin | item | `#c:raw_materials/tin` | 0 | Metallic, Oceanic |
| Lead | item | `#c:raw_materials/lead` | 0 | Metallic, Volcanic |
| Silver | item | `#c:raw_materials/silver` | 0 | Metallic, Crystalline |
| Nickel | item | `#c:raw_materials/nickel` | 0 | Metallic, Volcanic |
| Osmium | item | `#c:raw_materials/osmium` | 0 | Metallic only |
| Zinc | item | `#c:raw_materials/zinc` | 0 | Metallic, Volcanic |
| Uranium | item | `#c:raw_materials/uranium` | 2 | Anomaly, Metallic, Volcanic |
| Water | fluid | `minecraft:water` | 0 | Oceanic, Atmospheric |
| Lava | fluid | `minecraft:lava` | 0 | Volcanic, Anomaly |
| Crude Oil | fluid | `#c:crude_oil`, `#c:oil` | 0 | Oceanic, Volcanic, Metallic |
| Argon | gas | `quantarift:argon` | 0 | Atmospheric, Volcanic |
| Neon | gas | `quantarift:neon` | 0 | Atmospheric, Crystalline |
| Xenon | gas | `quantarift:xenon` | 1 | Atmospheric, Anomaly |
| Helium-3 | gas | `quantarift:helium_3` | 2 | Atmospheric, Anomaly |
| Phase Plasma | gas | `quantarift:phase_plasma` | 1 | Anomaly, Volcanic |

Rates and energy costs per family are on the [Extraction](Extraction#rates-per-family) page.

### Adding families with a data pack

A data pack can add families with files in
`data/<namespace>/quantarift/resource_family/<name>.json`; the family id is `<namespace>:<name>`. A file names the
class, the ids or tags to resolve, the weight per archetype, the amount range, the deposit types, the lowest phase, the
base rate and the energy value. Unknown keys are rejected and logged.

New families only show up at addresses your world has not interacted with yet; frozen addresses keep their deposits.
The full format is on [For Mod Developers](For-Mod-Developers).
