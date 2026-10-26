# Energy

A Rift Complex runs on a lot of energy. It all goes into one store in the Power Injection Array, and every part of the
complex draws from there: calibration, dialing, holding the rift open, the observatory, the research projects and the
extraction jobs.

Numbers are the defaults of `config/quantarift-server.properties` (see [Configuration](Configuration)); all of them are
balancing starting points.

## Units

* **FE.** 1 FE = 1 Forge Energy (NeoForge) = 1 unit of Team Reborn Energy (Fabric). Rates are in FE per tick (FE/t);
  20 ticks are one second.

## Getting energy in

Energy enters only through the **Energy Port** of the Power Injection Array. The array takes 1 to 8 Energy Ports.

* **NeoForge:** the port is a standard energy receiver (energy capability). Cables and generators of any mod connect.
* **Fabric:** the port uses Team Reborn Energy, which is bundled with QuantaRift. It accepts what cables and
  generators push into it.
* Energy Ports only take energy; they never give any out.
* A port only works while the Power Injection Array is formed and linked to the Rift Gate and every part of the complex
  is loaded.

| Setting | Config key | Default |
|---|---|---:|
| Energy store of the complex | `energy.capacity` | 200,000,000 FE |
| Input per tick, all Energy Ports together | `energy.portMaxInputPerTick` | 4,000,000 FE/t |

The input limit is for the whole complex, not per port: more ports let you connect more lines, but not take in more
than 4,000,000 FE per tick.

### Where to get it

[QuantaVolt](https://github.com/CptGummiball/QuantaVolt) is the recommended energy source: a complete complex has been
tested to calibrate on QuantaVolt power alone. QuantaVolt is not required, though. Any mod that delivers FE on NeoForge
or Team Reborn Energy on Fabric works.

## Costs

The **difficulty** of the target address multiplies several costs (1.00 at `0 / 0 / 0` phase 0, up to 13.25 far out in
phase 15; see [Dimensions and Resources](Dimensions-and-Resources#difficulty)).

| What | Cost by default | Config keys |
|---|---|---|
| Calibration (once) | 4,000,000 FE over 200 ticks (10 s) | `energy.calibration`, `time.calibrationTicks` |
| Dialing | 12,000,000 FE × difficulty over 100 ticks (5 s) | `energy.dial`, `time.dialTicks` |
| Stabilising and holding the rift open | 20,000 FE × difficulty per tick; stabilising takes 120 ticks (6 s) | `energy.onlineUpkeepPerTick`, `time.stabilizeTicks` |
| Blind scan | 2,000,000 FE over 400 ticks (20 s) | `research.blindScanEnergy`, `research.blindScanTicks` |
| Triangulation | 1,000,000 FE over 300 ticks (15 s) | `research.refineEnergy`, `research.refineTicks` |
| Spectral search | 5,000,000 FE over 600 ticks (30 s) | `research.spectralEnergy`, `research.spectralTicks` |
| Focused probe | 8,000,000 FE × difficulty of the probed address over 600 ticks (30 s) | `research.probeEnergy`, `research.probeTicks` |
| Sector sweep | 10,000,000 FE over 1,200 ticks (60 s) | `research.sectorEnergy`, `research.sectorTicks` |
| Research projects | 5,000,000 to 60,000,000 FE each, spread over the project's time | see [Research tree](Exploration-and-Research#research-tree) |
| Extraction | per unit, depending on method, rate, difficulty and material | see [Extraction](Extraction#rate-factor-and-energy) |

* A complex in STANDBY uses no energy, except for a running observatory task or research project.
* Costs that run over time are drawn tick by tick.

### Holding a rift open

| Address | Difficulty | Dial (once) | Open rift (FE/t) | Open rift (FE/s) |
|---|---:|---:|---:|---:|
| 0, 0, 0, phase 0 | 1.00 | 12.0 M | 20.0 k | 400 k |
| 200, −100, 50, phase 1 | 1.58 | 18.9 M | 31.6 k | 631 k |
| 1500, 400, −900, phase 3 | 2.58 | 31.0 M | 51.7 k | 1.0 M |
| 4000, 2000, −3000, phase 6 | 4.18 | 50.1 M | 83.5 k | 1.7 M |
| 9000, −7000, 5000, phase 10 | 7.35 | 88.2 M | 146.9 k | 2.9 M |
| 20000, 15000, −12000, phase 15 | 13.25 | 159.0 M | 265.0 k | 5.3 M |

Holding the rift open is the main cost. One extraction job at rate ×1 adds roughly 5–10 % of it, at ×4 about half.

### Before you dial

The console shows the energy you need next to the Dial button ("Dial: … FE"): the dialing cost plus the upkeep for
the whole stabilisation. At difficulty 1 that is 12,000,000 + 120 × 20,000 = 14,400,000 FE. With less stored, dialing
is refused: "Not enough energy to open the rift: … of … FE."

### Order

Every tick the complex pays the rift upkeep first, then the extraction jobs, then the observatory task, then the
research project.

## When energy runs low

| Situation | What happens |
|---|---|
| During calibration | Calibration pauses (state LINKED) and goes on when enough energy for the rest is stored (POWER READY). |
| During DIALING, STABILIZING, ONLINE or EXTRACTING | **FAULT**: "Energy exhausted: … FE stored, … FE needed." The rift closes safely. |
| Extraction job | The job shows "no energy" and takes only as many units as the store can pay. |
| Observatory task or research project | It waits and goes on when energy comes back. |

After a fault:

* Nothing is lost: the receiver buffer, the jobs and the research stay as they are. The jobs wait for the rift.
* Press **Acknowledge** ("Fault acknowledged."). With all plants complete, the complex returns to STANDBY and keeps its
  calibration; then dial again.
* If a plant of the complex is incomplete while the complex is not open, the calibration is lost and has to be paid
  again.
* Faults only shut the complex down; they do not damage blocks.

The console ("Energy … / … FE"), [Jade](Integrations) ("Energy: … / … FE") and the
[monitors](Command-Terminal-and-Monitors) ("Energy …%") show the stored energy.
