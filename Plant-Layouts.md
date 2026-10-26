# Plant Layouts

A Rift Complex is not one building but ten: the Rift Gate and nine plants linked to it. How you arrange them is up to
you. This page explains the rules that shape a layout and shows three complete arrangements built in the game – a
compact block, an avenue and a campus with a central control room. All pictures show working complexes (every plant
linked, the rift open and extracting).

## What a complex needs

| Plant | Count | Size (width × depth × height) |
|---|---|---|
| Rift Gate Assembly | 1 | 21 × 3 × 22 (ring diameter 21) |
| Power Injection Array | 1 | 9 × 9 × 15 |
| Stabilization Tower | 4 | 5 × 5 × 13 each |
| Coordinate Computation Array | 1 | 11 × 7 × 9 |
| Dimensional Observatory | 1 | 13 × 13 × 12 (the dish turns on top) |
| Extraction Array | 1 | 11 × 11 × 9 |
| Matter Receiving Facility | 1 | 9 × 9 × 11 |

Every plant stands **behind its controller**: the controller is in the middle of the front, its front faces you while
you build. The Rift Build Projector shows the hologram of each plant before you place a block.

## Rules that shape a layout

* **Link range: 96 blocks** in a straight line from a plant's controller to the Rift Gate Controller (also upwards and
  downwards). Within that range the distance does not matter: no energy loss, no stability penalty.
* **Every plant needs its own blocks.** Two plants may stand side by side, but they must not share a block; the Rift
  Linker refuses a plant that overlaps another one of the complex.
* **One dimension.** All plants are in the dimension of the gate.
* **Everything must be loaded.** If the gate or any linked plant is in an unloaded chunk, the whole complex pauses (safely:
  nothing is lost, it goes on when the chunks load). QuantaRift never loads chunks. Keep the complex inside the area your
  players keep loaded – or use a chunk loader your server allows.
* **The console reaches 16 blocks.** At the gate you operate the complex from the Rift Gate Controller. Anywhere else
  within the link range a [Rift Command Terminal](#control-room) does the same.
* **Ports decide your pipes.** Energy goes into the Energy Port of the Power Injection Array; items, fluids and gases
  come out of the output ports of the Matter Receiving Facility. Put these two plants where your power and your storage
  are.

Server owners can change the link range (`link.range`, 16–512) and the gate ring (`structure.gateDiameter`) in
`config/quantarift-server.properties`.

## Compact block

All ten structures within about 46 × 31 blocks, nothing further than 24 blocks from the gate. The gate stands in front,
the four towers in a row right behind it, the larger plants in the back row.

![Compact layout from above](images/layouts/compact_top.png)

![Compact layout, the open rift in front](images/layouts/compact_oblique.png)

* **Good for:** small bases, survival worlds, single players. Everything is loaded as soon as you are near it, and you
  operate it right at the gate.
* **Keep in mind:** little room around the plants for pipes and power; plan the Energy Port and the output ports before
  you build the neighbours.

## Avenue

The plants line both sides of a road that leads straight to the gate (about 29 × 91 blocks, the farthest plant 78 blocks
from the gate). Their controllers face the road, so every controller, every port and every plant is reached from the
road. The road in the picture is Quantum Casing, an information board of monitors stands at its entrance.

![Avenue layout from above](images/layouts/avenue_top.png)

![Avenue layout, looking along the road at the gate](images/layouts/avenue_oblique.png)

* **Good for:** long, narrow building plots, showpiece bases, servers where visitors should see the plant.
* **Keep in mind:** the entrance of the road is about 85 blocks away from the gate; make sure the whole avenue stays
  loaded while the complex runs.

## Campus with a control room

The plants spread around the gate up to the edge of the link range (about 139 × 133 blocks, the farthest plant 90 blocks
from the gate). In the middle, between the gate and the plants, stands a shielded control room: a casing building with
glass windows, a wall of monitors and a Rift Command Terminal. The beams show which plant is linked to the gate.

![Campus layout from above](images/layouts/campus_top.png)

![Campus layout, the control room between the plants](images/layouts/campus_oblique.png)

![The campus at night](images/layouts/campus_night.png)

* **Good for:** large servers and team bases; each plant has room for its own power, pipes and decoration.
* **Keep in mind:** this is the layout that is most often partly unloaded. A complex this wide only runs while all of
  it is loaded – with the control room in the middle, a player there usually keeps everything loaded (depends on the
  server's simulation distance).

## Control room

![Inside the control room: monitor wall and Rift Command Terminal](images/layouts/campus_control_room.png)

* **Rift Command Terminal** – the Rift Operations Console away from the gate. Use the Rift Linker on the terminal, then
  on the Rift Gate Controller. It works anywhere within the link range of the gate, with the same access rules as the
  console (owner, team members, operators); the gate must be loaded. The hologram above the desk shows the state of the
  complex.
* **Rift Monitor** – shows the complex in the world without opening anything. Monitors placed side by side (same
  direction) become one screen, up to 8 × 8 blocks. Link one monitor with the Rift Linker and the whole screen follows;
  right-click turns the page (overview, extraction jobs, receiver buffer), sneak + right-click turns back. Monitors only
  show operating values, never addresses or atlas names, so they are safe in public places.

Quantum Casing and Quantum Glass connect to their own kind, so walls of a control room (and the plants themselves) look
like one surface with an outer frame.

## Planning checklist

1. Choose the spot of the gate first – every distance is measured from its controller.
2. Mark a circle of 96 blocks around it (less if your players rarely go there: everything must be loaded).
3. Place the Power Injection Array near your power and the Matter Receiving Facility near your storage.
4. Leave a corridor in front of every controller: you need it to link the plant and to reach its ports.
5. Build each plant with the Rift Build Projector, link it with the Rift Linker – the linker names a plant that is too
   far away or overlaps another one.
6. Add a control room with a terminal and monitors where your players spend their time.
