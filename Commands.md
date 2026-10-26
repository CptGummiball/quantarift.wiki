# Commands

QuantaRift has one command, `/quantarift`. Normal play needs only `team`; everything else is an operator tool for
testing, showcases and server administration.

* **Operators** means permission level 2 (the level of `/op`). Operator subcommands are not offered to other players.
* `<gate>` is the position of a **Rift Gate Controller**. If the block there is not one, the command answers
  "That is not a Rift Gate Controller."; if the gate is not formed yet, "The Rift Gate is not formed yet."
* Positions accept the usual forms (`x y z`, `~ ~ ~`, `^ ^ ^`). The operator tools need the positions to be loaded.

## Team – for owners

The player who places the Rift Gate Controller owns the Rift Complex that forms there. The owner and the team members can open its console; other
players get "You have no access to this Rift Complex." Only the owner decides which atlas addresses the team sees.

| Command | What it does |
|---|---|
| `/quantarift team <gate> list` | Shows the owner and all team members |
| `/quantarift team <gate> add <players>` | Adds one or more players to the team |
| `/quantarift team <gate> remove <players>` | Removes one or more players from the team |

* Any player may type the command, but only the **owner** of that gate (or an operator) can use it. Everyone else gets
  "Only the owner of this Rift Gate (or an operator) manages its team."
* `<players>` takes player names or selectors.
* Adding the owner does nothing. When the team is full, adding stops with "The team is full (N members)." The limit is
  `team.maxMembers` (default 16) in the [server configuration](Configuration).

Example: `/quantarift team 120 64 -30 add Alex`

## Operator tools

These subcommands need permission level 2. Several of them are development helpers: they skip the normal way of
building or powering a complex and are meant for testing and showcases, not for survival play.

| Command | Kind | What it does |
|---|---|---|
| `/quantarift build <structure> <pos>` | development helper | Places a complete plant with its controller at `<pos>`, facing the player who runs the command. That player becomes the owner (run from the server console, the plant gets no player owner). Ports get the minimum each plant needs; a receiver gets one item, one fluid and one gas port. Answers "Built <plant> (N blocks)." |
| `/quantarift energy <gate>` | development helper | Fills the energy buffer of the gate's complex up to `energy.capacity`. Answers "Added N FE." |
| `/quantarift linkall <gate>` | development helper | Links every formed, not yet linked plant controller in this dimension to the complex, as far as the normal link rules allow (range, no overlap). Answers "Linked N structures." |
| `/quantarift autopilot <gate>` | development helper | Drives the complex through the normal console steps (see below) |
| `/quantarift autopilot <gate> <keepEnergy> <jobs>` | development helper | The same, with `keepEnergy` (`true`/`false`) and the number of jobs to start (1 – 16) |
| `/quantarift display <display> <gate>` | development helper | Links a Command Terminal, or a whole Monitor, to the complex of the gate. The display must be within `link.range` blocks of the gate. Answers "Command Terminal linked to the Rift Gate at …" or "Monitor linked …" |
| `/quantarift open <gate>` | development helper | Opens the Rift Operations Console of that gate for you, wherever you stand. Must be run by a player |
| `/quantarift owner <gate> <player>` | administration | Gives the complex to one player: the complex, the owner of its plants' controllers (loaded ones) and – if that player has no research yet and the old owner owns no other complex – the research and atlas. The old owner keeps no access (add them to the team if needed). Answers "<player> now owns the complex at …" |
| `/quantarift resources` | administration | Lists every resource family with its class and the material it resolved to, or "disabled" with the candidates it tried |
| `/quantarift stats` | administration | One line: number of complexes, pinned dimensions, open consoles and resource families |

### `build` – structure names

`rift_gate`, `power_injector`, `stabilizer_tower`, `coordinate_array`, `observatory`, `extraction_array`,
`matter_receiver`. The command suggests them. The Rift Gate is built with the ring size `structure.gateDiameter`.
A complex needs four Stabilization Towers and one of each other plant; see [Plant Layouts](Plant-Layouts).

### `autopilot`

The autopilot presses the same console buttons a player would: it acknowledges faults, starts research projects,
runs blind scans and triangulations, dials a locked address and, once the deposits there are surveyed, starts
extraction jobs until the given number runs. It never skips durations and never creates energy, except with
`keepEnergy` set to `true`, which keeps the energy buffer full. Without the two optional arguments, `keepEnergy` is
`false` and one job is started. The autopilot is not saved; it ends when the server stops.

### `resources`

Useful after adding a data pack: it shows which material families resolve on this server and which stay disabled
because no installed mod provides the material. See [Dimensions and Resources](Dimensions-and-Resources) and
[For Mod Developers](For-Mod-Developers).
