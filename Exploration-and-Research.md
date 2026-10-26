# Exploration and Research

Before you can extract anything, you have to find a dimension. Every target is an **address** (x, y, z and a phase, see
[Dimensions and Resources](Dimensions-and-Resources)). You do not know any address at the start: the Dimensional
Observatory picks up blurred signals, you sharpen them until they lock, and only a locked address can be dialed. Once
the rift is open there, the complex learns more about the dimension the longer it stays open.

Everything on this page is done in the [Rift Operations Console](The-Rift-Console) of a calibrated complex. Durations and
energy costs are the defaults of `config/quantarift-server.properties` (see [Configuration](Configuration)); all of them
are balancing starting points.

## What you know about an address

Knowledge is kept per address. It only ever goes up.

| Level (console) | How you reach it | What you see |
|---|---|---|
| Unknown | – | nothing; the live scene shows "Unresolved space - static" |
| Signature locked | lock a signal (triangulation, or a focused probe) | the exact address, the archetype, temperature and atmosphere; the address enters your atlas and can be dialed |
| Surveyed | keep the rift open at the address for `research.surveyTicks` (600 ticks = 30 s by default) | the deposits: where they are, which material family, their rate. Extraction jobs can start now |
| Analysed | keep the rift open for `research.analyzeTicks` (1,800 ticks = 90 s by default) | the remaining reserve and the type of every deposit |

* Survey and analysis only advance while the rift is **open at that address** (ONLINE or EXTRACTING). The time adds up
  over several openings; you do not have to stay in one go.
* The [Deep Survey](#research-tree) research halves both times.
* Reaching Surveyed gives 10 research data, reaching Analysed gives 20 data and one material sample of the dimension's
  archetype.
* Before you have surveyed a dimension, the console says "Open the rift here to survey the deposits." Starting a job
  too early fails with "Deposits are not surveyed yet; keep the rift open for a while."

## Blind scan

The **Blind scan** button starts a scan in the Dimensional Observatory.

* Cost: `research.blindScanEnergy` (2,000,000 FE) over `research.blindScanTicks` (400 ticks = 20 s) by default.
* Result: one new **signal** in the SIGNALS list, shown as "Signal (number) ±(uncertainty)". The true address is
  somewhere within ± the uncertainty on each of the three axes around the estimate. The phase of the estimate is
  already correct.
* A fresh signal starts at `research.initialUncertainty` (48 by default), less with [precision research](#precision-tiers).
* Each scan reaches a little further: the search radius and the highest phase you can find grow with the number of
  scans you have made. Low phases come up more often than high ones.
* Results depend only on the world seed, the owner and the scan number. Reloading the world or retrying does not give
  a different result.
* The list keeps up to 32 signals. When it overflows, the oldest signal that is not locked is dropped.

## Triangulation

Select an open signal and press **Triangulate**.

* Cost: `research.refineEnergy` (1,000,000 FE) over `research.refineTicks` (300 ticks = 15 s) by default.
* Every triangulation divides the uncertainty (by 2 without research, more with precision research). When it drops to
  1 or below, the signal **locks**: the exact address is known ("Signature locked") and goes into your atlas.
* With default settings and no research, a blind-scan signal locks after 5 triangulations.
* The observatory runs one task at a time: blind scan, triangulation, spectral search, focused probe or sector sweep.
  A second one is refused with "The observatory is busy."

## The atlas

Every locked address is an entry in the ATLAS list. New entries are called "Signal 001" and so on (after a focused
probe: "Probe" and the address).

* **Name:** the pencil button opens a text field ("Name of this address"), up to 32 characters.
* **Favourite:** the star button. Favourites are listed first, the rest in the order they were found.
* **Sharing:** the owner of the complex sees a share button: "Shared with team" or "Private". New entries are shared.
  Private entries are marked with ⊘ in the list.
* The list marks the address the rift is open at with ◉; the colour of an entry shows how much you know about it.
* Click an entry to view it in the live scene and the DEPOSITS panel, and to dial it.

### Team members

The research belongs to the **owner** of the complex. Team members (added with the `team` command, see
[Commands](Commands); at most `team.maxMembers`, 16 by default) work with the owner's signals, atlas and research
tree.

* Members see only atlas entries that are shared, and no locked signal that leads to a private entry.
* Members can rename and mark favourites on the entries they see.
* **Only the owner** (or an operator) changes whether an entry is shared. Anyone else gets "Only the owner of the
  complex can do that."

## Dialing an address

Select an address in the atlas and press **Dial**. The button shows the energy you need
("Dial: … FE"); see [Energy](Energy) for the costs.

* The complex must be in STANDBY ("Dialing needs STANDBY (now: …)").
* The address must be locked ("That address is not locked yet. Triangulate its signal first.").
* The complex goes through DIALING and STABILIZING to ONLINE. From then on the dimension is surveyed and analysed
  while it stays open (see above).
* **View open rift** brings the console back to the address the rift is open at.

## Spectral search

After the **Spectral Analysis** research you can search for one material family instead of scanning blind.

* Needs the research and at least one locked address in the atlas ("Spectral search needs the Spectral Analysis
  research and one locked address.").
* Choose the family with the arrows next to its name and press **Spectral search**. Only families that an installed
  mod can provide are offered.
* Cost: `research.spectralEnergy` (5,000,000 FE) over `research.spectralTicks` (600 ticks = 30 s) by default.
* The observatory checks up to `research.spectralCandidates` (96) addresses for a deposit of that family. The first
  match becomes a new signal with **half** the uncertainty of a blind-scan signal. The reach grows with the number of
  blind scans you have made.
* If no candidate matches, you get no signal (you still get the research data).
* The signal is not locked yet: triangulate it as usual.

## Focused probe

With **Coordinate Synthesis** (precision tier 3) a text field "x y z phase" and a **Probe** button appear.

* Type any address (phase 0 to 15) and press Probe. A wrong format is refused with "Enter the address as: x y z phase
  (phase 0 to 15)."
* Cost: `research.probeEnergy` (8,000,000 FE) **times the difficulty** of the address, over `research.probeTicks`
  (600 ticks = 30 s) by default.
* When it finishes, the address is locked directly and goes into the atlas. An address you already know is refused
  ("This address is already known.").

## Sector sweep

The **Sector Sweep** research adds a **Sector sweep** button below the atlas. It searches the neighbourhood of a known
address. Neighbouring addresses have similar dimensions, so this finds "more like this".

* Select an atlas entry as the centre ("Select an address from your atlas as the centre.").
* Cost: `research.sectorEnergy` (10,000,000 FE) over `research.sectorTicks` (1,200 ticks = 60 s) by default.
* Finds up to `research.sectorSignals` (3) new signals within `research.sectorRadius` (48) on each axis and at most one
  phase above or below the centre. It may find fewer.
* The new signals start at a third of the uncertainty a blind scan would have; triangulate them as usual.

## Research data and samples

Research projects cost **research data** and **material samples**. The console shows both in the research tree view.

| Source | Research data |
|---|---:|
| Blind scan | 2 |
| Triangulation | 1 |
| Locking a signal (on top of the triangulation) | 5 |
| Spectral search | 3 |
| Focused probe | 2 |
| Sector sweep | 4 |
| Address reaches Surveyed | 10 |
| Address reaches Analysed | 20 |

Material samples belong to an archetype (Metallic world, Volcanic world, Atmospheric world, Oceanic world, Crystalline
world, Anomaly):

* **Analysis:** one sample of the dimension's archetype when an address reaches Analysed.
* **Extraction:** one sample for every 5,000 units (items or mB) extracted in dimensions of that archetype.

A fully worked new address gives about 42 data. The whole tree needs 620 data and 19 samples, so plan on exploring
roughly 15 addresses in several archetypes.

## Research tree

Press **Research tree** in the console to switch from the live scene to the tree. Colours: "Green: done · cyan: ready ·
orange: data or samples missing · grey: locked". Click a project to start it.

* Projects run in the **Coordinate Computation Array**, one at a time per complex ("The Coordinate Computation Array is
  already computing a project.").
* Data and samples are paid when the project starts. The energy is drawn tick by tick while it runs.
* Without energy, during a FAULT or while a plant is incomplete, the project waits and goes on later. Nothing is lost.
* Durations are multiplied by `research.timeScale` (1.0 by default).
* "any" samples are taken from whatever samples you have left after the named ones.

| Project | Requires | Data | Samples | Energy (FE) | Time | Effect |
|---|---|---:|---|---:|---:|---|
| Interferometry | – | 15 | – | 8,000,000 | 60 s | Precision tier 1: blind-scan signals start a third sharper, triangulation narrows faster |
| Spectral Analysis | Interferometry | 30 | 1 any | 12,000,000 | 90 s | unlocks the spectral search |
| Quantum Phase Lock | Spectral Analysis | 60 | 2 any | 25,000,000 | 120 s | Precision tier 2: signals start at a third of the blind uncertainty |
| Coordinate Synthesis | Quantum Phase Lock | 120 | 1 Anomaly + 3 any | 60,000,000 | 180 s | Precision tier 3: the focused probe |
| Phase Anchors I | Interferometry | 25 | 1 any | 15,000,000 | 90 s | +10 % stability reach of the towers in distant and high phases |
| Deep Survey | Spectral Analysis | 35 | 1 Oceanic world | 15,000,000 | 90 s | surveys and analyses take half the time |
| Phase Anchors II | Phase Anchors I, Quantum Phase Lock | 80 | 1 Crystalline world | 40,000,000 | 150 s | another +10 % stability reach |
| Sector Sweep | Deep Survey | 50 | 1 Volcanic world + 1 any | 25,000,000 | 120 s | unlocks the sector sweep |
| Receiver Expansion | – | 10 | – | 5,000,000 | 45 s | doubles the receiver buffer for items, fluids and gases |
| Harmonic Drills | Interferometry | 20 | 1 Metallic world | 10,000,000 | 75 s | every extracted unit costs 20 % less energy |
| Parallel Extraction | Receiver Expansion, Harmonic Drills | 40 | 2 any | 20,000,000 | 120 s | two more extraction jobs at the same time |
| Precision Lance | Harmonic Drills | 45 | 1 Crystalline world + 1 Metallic world | 20,000,000 | 120 s | the Precision lance method (see [Extraction](Extraction)) |
| Anomaly Harvest | Precision Lance, Phase Anchors I | 90 | 2 Anomaly | 50,000,000 | 180 s | the Anomaly harvest method (see [Extraction](Extraction)) |

Whole tree: 620 data, 19 samples, 305,000,000 FE and about 24 minutes of computing.

## Precision tiers

The console shows your tier as "Precision tier (number)".

| Tier | Research | Fresh blind-scan signal (default 48) | Each triangulation divides by | Triangulations to lock a blind-scan signal |
|---|---|---:|---:|---:|
| 0 | – | ±48 | 2 | 5 |
| 1 | Interferometry | ±32 (two thirds) | 2.5 | 3 |
| 2 | Quantum Phase Lock | ±16 (one third) | 3 | 2 |
| 3 | Coordinate Synthesis | ±8 (one sixth) | 4 | 2, or a focused probe |

Spectral searches start at half and sector sweeps at a third of these values (never below ±2).
