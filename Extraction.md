# Extraction

Extraction jobs mine the deposits of the dimension the rift is open at. The Extraction Array runs the jobs, the matter
arrives in the receiver buffer of the Matter Receiving Facility, and your pipes pull it out of its output ports. All of
it is booked on the server: what a job takes from a deposit is exactly what lands in the buffer.

Numbers are the defaults of `config/quantarift-server.properties` (see [Configuration](Configuration)) and of the
balancing report; all of them are starting points.

## Starting a job

1. Open the rift at the address (see [Exploration and Research](Exploration-and-Research)). The complex is ONLINE.
2. Keep it open until the address is **Surveyed**.
3. View the address the rift is open at (**View open rift**).
4. In DEPOSITS, select a deposit, choose the **Method** (only if more than one is possible) and the **Rate**, then press
   **Extract**.

The complex switches to EXTRACTING while at least one job works at the open address.

| Message | Meaning |
|---|---|
| The rift is not open. | Dial the address first. |
| Deposits are not surveyed yet; keep the rift open for a while. | Wait for the survey. |
| Select the address the rift is open at first. | You are viewing another address; press View open rift. |
| No installed mod provides this material (…) | The material family resolves to nothing installed (see below). |
| This method cannot work this deposit (research or place): … | Wrong resource class, wrong place, or the research is missing. |
| Job #… already works this deposit. | One job per deposit. |
| At most … jobs at once. | The job limit is reached (see below). |

## Extraction methods

Each deposit has a standard method that needs no research. Two more methods come from research.

| Method | Works on | Needs | Energy factor | Rate factor | Deposit used per unit | Extra |
|---|---|---|---:|---:|---:|---|
| Surface sweep | item deposits with a depth below 0.45 | – | 0.9 | 1.0 | 1.0 | standard for shallow ore |
| Deep core drill | item deposits with a depth of 0.45 or more | – | 1.15 | 1.0 | 1.0 | standard for deep ore |
| Fluid pump | fluid deposits | – | 1.0 | 1.0 | 1.0 | standard for fluids |
| Atmospheric harvester | gas deposits | – | 1.05 | 1.0 | 1.0 | standard for gases |
| Precision lance | any item deposit | Precision Lance research | 1.6 | 0.7 | 0.8 | a deposit lasts a quarter longer |
| Anomaly harvest | any class, in Anomaly dimensions, and Rift Crystal or Phase Plasma deposits anywhere | Anomaly Harvest research | 2.2 | 1.25 | 1.0 | one **Rift Crystal** for every 64 units |

* The Precision lance delivers one unit for 0.8 units of the deposit. Fractions are carried over, so nothing is lost or
  created.
* Rift Crystals from the Anomaly harvest go into the item buffer. If it is full, the crystals are kept as owed by the
  job and delivered as soon as there is room.

## Rate factor and energy

The **Rate** button sets the rate factor of a new job: each click doubles it (×1, ×2, ×4), then it starts again at
×0.25 and ×0.5. The server accepts 0.25 up to `extraction.maxRateFactor` (4.0 by default).

The output grows with the rate factor, but the energy per unit grows faster:

> energy per unit = base cost × rate^(`extraction.rateEnergyExponent` − 1) × method factor × address difficulty ×
> family value × research factor

| Base cost | Config key | Default |
|---|---|---:|
| per item | `extraction.itemEnergyPerUnit` | 12,000 FE |
| per mB of fluid | `extraction.fluidEnergyPerMb` | 40 FE |
| per mB of gas | `extraction.gasEnergyPerMb` | 60 FE |

* With the default exponent 1.35, rate ×4 gives four times the output, but every unit costs 1.62 times as much.
* The **difficulty** of the address grows with distance and phase (see [Dimensions and Resources](Dimensions-and-Resources)).
* The **family value** makes rare materials cost more (diamond 8, netherite scrap 30; see the table below).
* **Harmonic Drills** research: ×0.8.
* The Anomaly harvest uses the base cost of the deposit's class.

Energy per unit at difficulty 1, family value 1, without research:

| Method | Class | FE per unit ×1 | FE per unit ×4 |
|---|---|---:|---:|
| Surface sweep | item | 10,800 | 17,545 |
| Deep core drill | item | 13,800 | 22,418 |
| Fluid pump | fluid (per mB) | 40 | 65 |
| Atmospheric harvester | gas (per mB) | 63 | 102 |
| Precision lance | item | 19,200 | 31,190 |
| Anomaly harvest | any (gas shown) | 132 | 214 |

## Rates per family

One job at rate ×1 and ×4, difficulty 1, items with the Deep core drill. A real deposit differs: its purity changes the
rate (×0.94 to ×1.3), regenerative deposits run at ×0.8 and abundant ones at ×0.45. The console shows each deposit's
own rate. B = bucket (1,000 mB).

| Family | Class | Base rate (units/s) | Value | Per job ×1 | Per job ×4 | FE/t per job ×1 | FE/t per job ×4 |
|---|---|---:|---:|---:|---:|---:|---:|
| Amethyst | item | 1.5 | 1.5 | 90/min | 360/min | 1.6 k | 10.1 k |
| Argon | gas | 150 | 1 | 9 B/min | 36 B/min | 473 | 3.1 k |
| Coal | item | 2.5 | 1 | 150/min | 600/min | 1.7 k | 11.2 k |
| Copper | item | 2.2 | 1 | 132/min | 528/min | 1.5 k | 9.9 k |
| Crude Oil | fluid | 120 | 2 | 7.2 B/min | 28.8 B/min | 480 | 3.1 k |
| Diamond | item | 0.2 | 8 | 12/min | 48/min | 1.1 k | 7.2 k |
| Echo Shards | item | 0.03 | 20 | 1.8/min | 7.2/min | 414 | 2.7 k |
| Emerald | item | 0.15 | 8 | 9/min | 36/min | 828 | 5.4 k |
| Glowstone | item | 2.0 | 1.5 | 120/min | 480/min | 2.1 k | 13.5 k |
| Gold | item | 1.0 | 2 | 60/min | 240/min | 1.4 k | 9.0 k |
| Helium-3 | gas | 30 | 3 | 1.8 B/min | 7.2 B/min | 284 | 1.8 k |
| Iron | item | 2.0 | 1 | 120/min | 480/min | 1.4 k | 9.0 k |
| Lapis Lazuli | item | 1.8 | 1 | 108/min | 432/min | 1.2 k | 8.1 k |
| Lava | fluid | 150 | 1.5 | 9 B/min | 36 B/min | 450 | 2.9 k |
| Lead | item | 1.8 | 1 | 108/min | 432/min | 1.2 k | 8.1 k |
| Neon | gas | 120 | 1 | 7.2 B/min | 28.8 B/min | 378 | 2.4 k |
| Netherite Scrap | item | 0.04 | 30 | 2.4/min | 9.6/min | 828 | 5.4 k |
| Nickel | item | 1.6 | 1 | 96/min | 384/min | 1.1 k | 7.2 k |
| Osmium | item | 1.5 | 1.5 | 90/min | 360/min | 1.6 k | 10.1 k |
| Phase Plasma | gas | 25 | 3 | 1.5 B/min | 6 B/min | 236 | 1.5 k |
| Prismarine | item | 1.5 | 1.5 | 90/min | 360/min | 1.6 k | 10.1 k |
| Quartz | item | 2.0 | 1 | 120/min | 480/min | 1.4 k | 9.0 k |
| Redstone | item | 2.5 | 1 | 150/min | 600/min | 1.7 k | 11.2 k |
| Rift Crystal | item | 0.5 | 3 | 30/min | 120/min | 1.0 k | 6.7 k |
| Silver | item | 1.0 | 2 | 60/min | 240/min | 1.4 k | 9.0 k |
| Tin | item | 2.0 | 1 | 120/min | 480/min | 1.4 k | 9.0 k |
| Uranium | item | 0.3 | 4 | 18/min | 72/min | 828 | 5.4 k |
| Water | fluid | 250 | 1 | 15 B/min | 60 B/min | 500 | 3.3 k |
| Xenon | gas | 60 | 2 | 3.6 B/min | 14.4 B/min | 378 | 2.5 k |
| Zinc | item | 1.8 | 1 | 108/min | 432/min | 1.2 k | 8.1 k |

For comparison: holding the rift open costs 20,000 FE per tick at difficulty 1 (see [Energy](Energy)). One job at ×1
adds roughly 5–10 % of that, at ×4 about half.

## Job status

The EXTRACTION JOBS list shows every job with its status, its current rate and two buttons: pause/resume and remove.

| Status | Meaning |
|---|---|
| running | the job is extracting |
| receiver full | the buffer for this class is full: nothing is mined, no energy is used |
| no energy | the complex cannot pay for one unit |
| waiting for rift | the rift is not open at this job's address |
| depleted | the deposit is empty |
| material unavailable | the material is not registered (mod removed) |
| stopped | paused by you |

## Number of jobs

* At most `extraction.maxJobs` (3 by default) jobs at once, **+2** with the Parallel Extraction research.
* The limit counts every job that is not paused, also jobs at other addresses and depleted jobs. Pause or remove jobs
  you no longer need to free a slot.
* Jobs stay when you close the rift or dial another address. They show "waiting for rift" and go on when you open the
  rift at their address again.
* Starting a job on a deposit whose job you paused resumes that job with the new rate.
* Extraction is simulated every `extraction.sliceTicks` (10) ticks.

## Receiver buffer and backpressure

The matter is held in the receiver buffer of the complex until a pipe pulls it out. Each class has its own capacity,
shared by all materials of that class:

| Class | Config key | Default | With Receiver Expansion |
|---|---|---:|---:|
| Items | `buffer.items` | 4,096 items | 8,192 items |
| Fluids | `buffer.fluidMb` | 512,000 mB | 1,024,000 mB |
| Gases | `buffer.gasMb` | 512,000 mB | 1,024,000 mB |

* A job only mines what fits into the buffer. When the buffer of its class is full, the job shows "receiver full",
  takes nothing from the deposit and uses no energy. It starts again as soon as there is room.
* Nothing is ever deleted: closing the rift, a fault or an unloaded plant leaves the buffer as it is.
* The console's RECEIVER BUFFER panel and the [monitors](Command-Terminal-and-Monitors) show what it holds.

## Output ports

The buffer is emptied through the **Item Output Port**, **Fluid Output Port** and **Gas Output Port** of the Matter
Receiving Facility. The facility needs at least one and allows up to 16 output ports in any mix.

* Output ports do not push. Pipes or other machines must **pull** from them (with Pipster: a pipe in Extract or Both
  mode).
* Items and fluids go into the pipes of any mod (Fabric Transfer API, NeoForge capabilities).
* **Gases** go only through [Pipster](https://github.com/CptGummiball/Pipster) gas pipes. Fluids that Pipster counts as
  gaseous come out of the Fluid Output Port; Pipster decides how it moves them.
* Ports only work while the facility is formed and linked and every part of the complex is loaded.

## Depletion and regeneration

| Deposit type (console) | Behaviour |
|---|---|
| Finite deposit | runs dry for good |
| Regenerative deposit | recovers 2 % of its initial amount per Minecraft day (24,000 ticks), up to the initial amount |
| Abundant, rate-limited | very large (×12), but extracted at ×0.45 |

* A deposit recovers also while no job works it; the gain is booked the next time a job runs on it. A depleted job on a
  regenerative deposit picks up again once there is something to take and the rift is open there.
* You see the remaining reserve only after the address is **Analysed**.

## When a mod is removed

* A deposit is bound to one concrete item, fluid or gas on its first extraction. It never switches to another one on
  its own.
* If the mod of that material is removed, the job shows "material unavailable" and stops. It goes on if the material
  is registered again.
* Matter of unknown materials stays in the buffer, but the ports do not offer it until the material is registered again.
* A deposit whose family no installed mod can provide is shown, but no job can start on it ("No installed mod provides
  this material (…)").

## Samples from extraction

Every 5,000 units (items or mB) extracted in dimensions of one archetype give one material sample of that archetype
for the [research tree](Exploration-and-Research#research-tree).
