# Command Terminal and Monitors

Two blocks for a control room: run the complex from anywhere within its link range, and see how it is doing at a
glance.

![A control room: monitor wall and command terminal](images/layouts/campus_control_room.png)

## Rift Command Terminal

The Rift Operations Console away from the gate – for example in a shielded control room with a view over the whole
complex.

1. Place the terminal anywhere within **96 blocks** of the Rift Gate Controller (`link.range`), in the same dimension.
2. Use the **Rift Linker** on the terminal, then on the Rift Gate Controller. The screen lights up and a small hologram
   above the desk shows the state of the complex.
3. Right-click the terminal: the console opens, exactly as at the gate.

* The same people may use it as the console at the gate: the owner, team members and operators.
* The **gate must be loaded** when you open the console (a player nearby). QuantaRift never loads chunks; if the gate is
  not loaded, the terminal says so.
* You use the console within 16 blocks of the terminal. If the terminal is removed or linked to another complex, an
  open console stops working.
* Sneak-use the Rift Linker on the terminal to unlink it.

## Rift Monitor

Shows the complex in the world without opening anything.

* **Big screens:** monitors placed side by side, all facing the same way, form one screen of up to 8 × 8 blocks with a
  single frame. The screen is the largest rectangle that starts at its bottom-left monitor (as seen from the front);
  monitors that stick out of the rectangle stay dark.
* **Link:** use the Rift Linker on any monitor of the screen, then on the Rift Gate Controller – the whole screen follows.
  Monitors added later take over the link. Sneak-use the linker on a monitor to unlink the screen.
* **Pages:** right-click turns the page, sneak + right-click turns back:
  * **Overview** – state, energy, stability (with the required minimum), the kind of dimension while the rift is open,
    the running observatory task, plants that are not loaded, number of jobs and total rate.
  * **Extraction jobs** – every job with its resource and rate.
  * **Receiver buffer** – fill level of items, fluids and gases and the biggest stocks.
* Monitors only show operating values – never addresses or atlas names – so they are safe in public places.
* When the gate is removed, the screen shows "Complex offline".

## Operators

`/quantarift display <display> <gate>` links a terminal or a whole monitor screen without the linker (operators only,
same range rule). See [Commands](Commands).
