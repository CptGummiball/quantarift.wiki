# FAQ

### Is there a single jar for all versions?

No, on purpose. Some files cover a few neighbouring versions, but only where the very same file was
tested on each of them. See [Supported Versions](Supported-Versions).

### Can I use QuantaRift in my modpack?

Yes, as long as the jar files stay exactly as published. See [License and Permissions](License-and-Permissions).

### Where do I download QuantaRift?

Only on Modrinth and CurseForge. Files from other sources are not official.

### Do I travel to the dimensions? Does QuantaRift create new worlds?

No. All target dimensions are virtual: QuantaRift creates no dimensions, loads no extra chunks and teleports nobody. The
rift is a view and a channel – what the complex extracts appears in the Matter Receiving Facility.

### My complex stopped. Why?

Most often a part of it is not loaded: the whole complex pauses while the gate or any linked plant is in an unloaded
area, and goes on when it loads (nothing is lost). The console and the monitors name the plant. Other causes: not enough
energy (FAULT, press Acknowledge after fixing it), a broken plant (the controller names the wrong block) or a full
receiver buffer (the jobs wait until you pull from the output ports).

### Do I need QuantaVolt?

No. Any FE energy source works (on Fabric: Team Reborn Energy). QuantaVolt is recommended because its generators and
storage are made for the energy a complex needs. See [Energy](Energy).

### Can my friends use my complex?

Yes: `/quantarift team <gate> add <player>` ([Commands](Commands)). Team members can operate the console; your private
atlas entries stay private until you share them.

### Are monitors safe in public places?

Yes. Monitors only show operating values (state, energy, stability, jobs, buffer), never addresses or atlas names.

### How far apart may the plants be?

Up to 96 blocks from the Rift Gate Controller (straight line, server setting `link.range`). Ideas: [Plant Layouts](Plant-Layouts).
