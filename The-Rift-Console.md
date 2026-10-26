# The Rift Operations Console

Right-click the **Rift Gate Controller** (or a linked [Command Terminal](Command-Terminal-and-Monitors)) to open the
console. You can use it within 16 blocks of the block you opened it at. Everyone who may operate the complex – the
owner, team members and operators – can use it; the server checks every button.

![The console with the live scene](images/console/console.png)

## Layout

* **Top bar:** the complex state on the right (UNBUILT, STRUCTURE VALID, LINKED, POWER READY, CALIBRATING, STANDBY,
  DIALING, STABILIZING, ONLINE, EXTRACTING, SHUTDOWN, FAULT) and the switch between **Live scene** and **Research tree**.
* **Left column:**
  * **RESEARCH** – Blind scan, Triangulate, Spectral search and, with research, the focused probe and the sector sweep.
  * **SIGNALS** – the open signals with their uncertainty.
  * **ATLAS** – your locked addresses: name them, mark favourites, share them with your team or keep them private
    (only the owner decides what the team sees).
* **Middle:** the live scene of the address you look at – the virtual dimension with its terrain, deposits, the machines
  of your jobs and the crater they dig. It follows the server's data. Drag to rotate, right-drag to pan, use the wheel to
  zoom and press R to reset. Click the quality label under the scene to change the graphics quality, shift-click it to
  switch to the lighter 2.5D view; graphics cards without the offscreen buffer get the 2.5D view on their own
  ([Configuration](Configuration)).
* **Right column:**
  * **RIFT** – where the rift is open, energy, stability (with the minimum it needs), the dial cost, and the Dial, Shut
    down or Acknowledge (after a fault) buttons. Missing or unloaded plants are listed here.
  * **DEPOSITS** – what the observatory found at this address, with method and rate for a new job.
  * **EXTRACTION JOBS** – running jobs, their rate and status; pause, resume or remove them.
  * **RECEIVER BUFFER** – what waits in the Matter Receiving Facility, per items, fluids and gases.

## Research tree

![The research tree](images/console/research_tree.png)

Projects run in the Coordinate Computation Array. Hover a project to see its costs; click a project you can start. See
[Exploration and Research](Exploration-and-Research) for every project.

## Good to know

* The console only shows what you know: addresses you have not locked, private atlas entries of the owner and
  information from other teams never reach your screen.
* Closing the console changes nothing – the complex keeps running as long as it is loaded.
* Several players can have the console open at the same time.
