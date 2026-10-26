# Getting Started

QuantaRift is an endgame project: a complex of ten structures that mines virtual dimensions for items, fluids and gases.
Nothing is generated in your world and nobody travels anywhere – the rift opens inside the gate ring, and what the
complex extracts comes out of its ports. This page takes you from the first block to the first extraction.

**You need:** QuantaRift and [Pipster](https://github.com/CptGummiball/Pipster) (required), a source of FE
energy (on Fabric: Team Reborn Energy) – [QuantaVolt](https://github.com/CptGummiball/QuantaVolt) is recommended, but
any energy mod works – and plenty of iron, obsidian, copper, diamonds and a nether star for the gate.

![A complete complex with the rift open](images/layouts/compact_oblique.png)

## 1. Tools

Craft a **Rift Linker** and a **Rift Build Projector** ([Recipes](Recipes)). Most parts start from **Quantum Casing**
(16 per craft).

![Rift Build Projector hologram](images/console/projector.png)

Place the projector where a plant should stand: it shows a hologram of the plant – missing blocks glow in the colour of
their part, wrong blocks are red. Right-click switches to the next plant, sneak + right-click turns it off.

## 2. Build the plants

A complex needs:

* the **Rift Gate Assembly** (the ring – build it first, every distance is measured from its controller),
* a **Power Injection Array** with at least one Energy Port,
* four **Stabilization Towers**,
* a **Coordinate Computation Array**, a **Dimensional Observatory**, an **Extraction Array**,
* a **Matter Receiving Facility** with at least one output port.

Every plant has a build page with a step-by-step guide from the game: [Plants](Plants). Each plant stands behind its
controller; when it is complete, right-click the controller and it reports "formed" (or names the first wrong block and
its position).

All plants must be within **96 blocks** of the Rift Gate Controller and must not share blocks. Ideas for arranging them:
[Plant Layouts](Plant-Layouts).

## 3. Link them

Use the Rift Linker on a plant's controller, then on the Rift Gate Controller. Repeat for all nine plants. The linker
names a plant that is too far away or overlaps another one.

## 4. Power and calibration

Connect your energy source to the Energy Port(s) of the Power Injection Array. Right-click the Rift Gate Controller: the
**Rift Operations Console** opens. Its state goes LINKED → POWER READY → CALIBRATING → STANDBY on its own. Details:
[Energy](Energy).

![The Rift Operations Console](images/console/console.png)

## 5. Find a dimension

In the console press **Blind scan**. The Dimensional Observatory finds a blurred **signal**; press **Triangulate** until
the signal locks. A locked address goes into your **atlas**. More ways to search (spectral search, focused probe, sector
sweep) come with research: [Exploration and Research](Exploration-and-Research).

## 6. Open the rift and extract

Select the address and press **Dial**. The rift opens (DIALING → STABILIZING → ONLINE) – the four towers must hold the
field above the required stability. While it is open, the observatory surveys the dimension and lists its
**deposits**. Pick a deposit and press **Extract**: the Extraction Array starts a job, and the Matter Receiving Facility
fills its buffer. Pull items, fluids and gases from its output ports with pipes (gases through Pipster).
[Extraction](Extraction) explains methods, rates and costs.

## 7. Next steps

* **Research:** the research tree in the console unlocks better scans, more jobs and new extraction methods.
* **Control room:** operate the complex from a [Command Terminal](Command-Terminal-and-Monitors) and watch it on monitors.
* **Team:** let friends operate your complex: `/quantarift team <gate> add <player>` ([Commands](Commands)).
