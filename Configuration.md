# Configuration

QuantaRift has two small configuration files in the `config` folder: one for the server (balance and safety) and one
for the client (the live scene in the console). Every number is a balancing starting point, not a final value.

## Server – `config/quantarift-server.properties`

Every gameplay rule is decided on the server; clients never change balance.

* The file is read **when the server starts** (also when a single-player world is opened). Changes take effect at the
  next start; there is no reload command.
* After reading, QuantaRift writes the file again with every key and a comment above each one, so new settings appear
  after an update. The comment names the allowed range.
* A value that cannot be read or is out of range is reported in the log and the **default is kept**. Unknown keys are
  reported too. If there was such a problem, the old file is saved as `quantarift-server.properties.bak` before it is
  rewritten.

Energy values are in FE. Durations are in ticks (20 ticks = 1 second).

### Structures and links

| Key | Default | Range | What it does |
|---|---|---|---|
| `structure.gateDiameter` | 21 | 21 – 31, odd | Diameter of the Rift Gate ring in blocks |
| `structure.validationBudgetPerTick` | 256 | 16 – 8,192 | Structure cells one controller checks per tick |
| `link.range` | 96 | 16 – 512 | Maximum distance of a linked structure from the gate controller (also used for Command Terminals and Monitors) |

### Energy

| Key | Default | Range | What it does |
|---|---|---|---|
| `energy.capacity` | 200,000,000 | at least 1,000,000 | Energy buffer of one Rift Complex |
| `energy.portMaxInputPerTick` | 4,000,000 | at least 1 | Maximum FE one energy port accepts per tick |
| `energy.calibration` | 4,000,000 | at least 0 | Total energy of the calibration |
| `energy.dial` | 12,000,000 | at least 0 | Energy to open a rift, multiplied by the address difficulty |
| `energy.onlineUpkeepPerTick` | 20,000 | at least 0 | Energy per tick while the rift is open, multiplied by the address difficulty |

### Rift timing and stability

| Key | Default | Range | What it does |
|---|---|---|---|
| `time.calibrationTicks` | 200 | 1 – 72,000 | Duration of the calibration |
| `time.dialTicks` | 100 | 1 – 72,000 | Duration of dialing |
| `time.stabilizeTicks` | 120 | 1 – 72,000 | Duration of the stabilisation ramp |
| `time.shutdownTicks` | 40 | 1 – 72,000 | Duration of a controlled shutdown |
| `stability.required` | 0.65 | 0.0 – 1.0 | Minimum field stability for the rift to stay open |

### Extraction and receiver buffer

| Key | Default | Range | What it does |
|---|---|---|---|
| `extraction.sliceTicks` | 10 | 1 – 200 | Extraction is simulated every N ticks |
| `extraction.maxJobs` | 3 | 1 – 16 | Parallel extraction jobs per complex |
| `extraction.maxRateFactor` | 4.0 | 0.25 – 64.0 | Highest rate factor a job may request |
| `extraction.rateEnergyExponent` | 1.35 | 1.0 – 3.0 | Energy per unit grows with rate^(exponent − 1) |
| `extraction.itemEnergyPerUnit` | 12,000 | at least 0 | Energy per extracted item |
| `extraction.fluidEnergyPerMb` | 40 | at least 0 | Energy per extracted mB of fluid |
| `extraction.gasEnergyPerMb` | 60 | at least 0 | Energy per extracted mB of gas |
| `buffer.items` | 4,096 | at least 1 | Receiver buffer for items |
| `buffer.fluidMb` | 512,000 | at least 1 | Receiver buffer for fluids (mB) |
| `buffer.gasMb` | 512,000 | at least 1 | Receiver buffer for gases (mB) |

### Research

| Key | Default | Range | What it does |
|---|---|---|---|
| `research.blindScanTicks` | 400 | 1 – 72,000 | Duration of a blind scan |
| `research.blindScanEnergy` | 2,000,000 | at least 0 | Energy of a blind scan |
| `research.refineTicks` | 300 | 1 – 72,000 | Duration of one triangulation |
| `research.refineEnergy` | 1,000,000 | at least 0 | Energy of one triangulation |
| `research.initialUncertainty` | 48 | 2 – 4,096 | Uncertainty radius of a fresh blind-scan signal |
| `research.timeScale` | 1.0 | 0.01 – 10.0 | Factor on the duration of research projects |
| `research.probeTicks` | 600 | 1 – 72,000 | Duration of a focused probe (coordinate synthesis) |
| `research.probeEnergy` | 8,000,000 | at least 0 | Energy of a focused probe, multiplied by the address difficulty |
| `research.spectralTicks` | 600 | 1 – 72,000 | Duration of a spectral search |
| `research.spectralEnergy` | 5,000,000 | at least 0 | Energy of a spectral search |
| `research.spectralCandidates` | 96 | 1 – 4,096 | Addresses one spectral search examines |
| `research.sectorTicks` | 1,200 | 1 – 72,000 | Duration of a sector sweep |
| `research.sectorEnergy` | 10,000,000 | at least 0 | Energy of a sector sweep |
| `research.sectorSignals` | 3 | 1 – 8 | Signals a sector sweep finds at most |
| `research.sectorRadius` | 48 | 4 – 1,024 | Search radius of a sector sweep on each axis |
| `research.surveyTicks` | 600 | 1 – 720,000 | Ticks the rift must stay open at an address until its deposits are surveyed |
| `research.analyzeTicks` | 1,800 | 1 – 720,000 | Ticks the rift must stay open at an address until its reserves are analysed |

See [Exploration and Research](Exploration-and-Research) for what these steps do.

### Team, network and safety

| Key | Default | Range | What it does |
|---|---|---|---|
| `team.maxMembers` | 16 | 0 – 256 | Team members per Rift Complex (the owner does not count); see [Commands](Commands) |
| `network.snapshotIntervalTicks` | 10 | 2 – 100 | How often the live scene of an open console is updated |
| `network.actionsPerSecond` | 10 | 1 – 100 | Console actions accepted per player and second |
| `safety.incidentDamage` | false | true/false | Faults may damage blocks. With `false`, faults only shut the rift down |

## Client – `config/quantarift-client.properties`

Visual only, never affects gameplay. The file is read when the game starts; an invalid value falls back to the
default and the file is written again with both keys.

| Key | Default | Values | What it does |
|---|---|---|---|
| `scene.mode` | AUTO | AUTO, FULL_3D, FLAT_2_5D | How the live scene in the console is drawn. AUTO: 3D, with an automatic fallback to the 2.5D view if the framebuffer fails. FLAT_2_5D: always the 2.5D view |
| `scene.quality` | HIGH | LOW, MEDIUM, HIGH | Terrain detail, particles and effects of the live scene |

What the quality levels change:

| Quality | Terrain grid | Particles and effects |
|---|---|---|
| LOW | 28 | 35 % |
| MEDIUM | 44 | 70 % |
| HIGH | 64 | 100 % |

In the console, the label below the live scene, on the right, shows the current view and quality (for example
`3D · HIGH`). Click it to switch to the next quality; shift-click to switch between the 2.5D view and the normal view.
These switches last until the game is closed; they are not written to the file. See
[The Rift Console](The-Rift-Console).
