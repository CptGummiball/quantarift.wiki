# Integrations

QuantaRift needs only [Pipster](https://github.com/CptGummiball/Pipster). Every other integration is optional and starts
only when the other mod is installed; no other mod is ever a dependency. What was tested is listed in the table at the
end of this page; everything else is **not tested**. See also [Supported Versions](Supported-Versions).

## Required

* **[Pipster](https://github.com/CptGummiball/Pipster)** 1.0.0 or later. Without Pipster the game does not start: the
  loader reports the missing dependency (checked on Fabric and NeoForge, Minecraft 1.21.1).
* QuantaRift registers its own gases through Pipster's public gas API: `quantarift:argon`, `quantarift:neon`,
  `quantarift:xenon`, `quantarift:helium_3` and `quantarift:phase_plasma` (unit mB).
* Gas output ports of the Matter Receiving Facility offer Pipster's gas handler (`pipster:gas_handler`). They only give
  gas out; nothing can be inserted.
* Gases of other mods are extracted only when they are registered with Pipster **and** a data pack family names them
  (see [For Mod Developers](For-Mod-Developers)).
* Fluids in the tag `#pipster:gaseous` are output as fluids; Pipster decides whether its pipes carry them as gas.

## Recommended

* **[QuantaVolt](https://github.com/CptGummiball/QuantaVolt)** – the recommended energy source. It is **not required**:
  any generator that delivers FE (NeoForge) or Team Reborn Energy (Fabric) to an energy port works. There is no code
  link between the two mods; they meet through the standard energy interfaces and Pipster's gas API. Tested: a complete
  Rift Complex calibrated using only power from QuantaVolt's Creative Battery at the energy port. See [Energy](Energy).

## Optional

| Mod | What it does |
|---|---|
| **[QuantaWorks](https://github.com/CptGummiball/QuantaWorks)** | No code integration. Loads and runs together with QuantaRift, Pipster and QuantaVolt in one game. |
| **Jade** | Looking at a plant controller, a port, the Build Projector, a Command Terminal or a Monitor shows its state (below). |
| **CC: Tweaked** | Every plant controller is a read-only peripheral of type `quantarift` (below). |
| **Mekanism** | Chemicals are not supported. Items, fluids and energy use the standard interfaces; Mekanism chemicals do not. Not tested. |

### Jade

| Looking at | Tooltip |
|---|---|
| Plant controller | Structure check ("Checking structure: n / total"), "Structure complete" or the exact error; "Not linked to a Rift Gate" when complete but not linked |
| Port | "Port of: <plant>" followed by the lines of its controller; "Port without a plant" when it belongs to none |
| Controller or port of a linked plant | in addition: rift state, energy (stored / capacity in FE), stability in %, the open address ("Open at …") and the number of extraction jobs (when there are any) |
| Build Projector | "Projecting: <plant> (on/off)" |
| Command Terminal, Monitor | "Not linked (Rift Linker)", or the gate it is linked to and the rift state ("Complex offline" if the complex no longer exists); a Monitor also shows its page |

### CC: Tweaked

Place a computer (or a wired modem) next to the controller of any QuantaRift plant. The peripheral is **read only**:
operating the rift stays with the console, where every action is checked per player (owner, team). All methods run on
the server thread.

`getInfo()` – a table about the plant:

| Field | Meaning |
|---|---|
| `structure` | plant type: `rift_gate`, `power_injector`, `stabilizer_tower`, `coordinate_array`, `observatory`, `extraction_array`, `matter_receiver` |
| `formed` | whether the structure is complete |
| `validating`, `validationProgress`, `validationTotal` | only while the structure is being checked |
| `error` | only when the structure is not complete: the error text |
| `linked` | whether the plant belongs to a Rift Complex |
| `state` | rift state, e.g. `standby`, `online`, `extracting`, `fault` (only when linked, like the fields below) |
| `fault` | fault code, only during a fault |
| `energy`, `energyCapacity` | stored energy and capacity in FE |
| `stability` | field stability from 0 to 1 |
| `target` | the address the rift is open at, as text |
| `jobs` | number of extraction jobs |

`getJobs()` – a list with one table per extraction job: `id`, `address` (text), `deposit` (index), `method`
(e.g. `surface_sweep`, `deep_core`, `fluid_pump`, `atmospheric_harvester`), `rateFactor`, `rate` (recent units per
second), `status` (`running`, `stalled_output`, `stalled_energy`, `waiting_rift`, `depleted`, `resource_unavailable`,
`stopped`), `enabled`, `total` (units extracted so far).

`getBuffer()` – a list with one table per material in the receiver buffer: `resource` (id), `class` (`item`, `fluid`,
`gas`) and `amount` (items or mB).

`getJobs()` and `getBuffer()` raise the error "this plant is not part of a Rift Complex" when the plant is not linked.

```lua
local rift = peripheral.find("quantarift")
local info = rift.getInfo()
print(info.structure, info.state, info.energy)
for _, entry in ipairs(rift.getBuffer()) do
  print(entry.resource, entry.amount)
end
```

## Other mods' pipes, cables and storage

QuantaRift has no transport system of its own. Its ports use the standard interfaces of the loader, so pipes, cables
and storage of other mods connect without an extra integration:

| Resource | Fabric | NeoForge |
|---|---|---|
| Items (output) | Fabric Transfer API | NeoForge item capability |
| Fluids (output) | Fabric Transfer API | NeoForge fluid capability |
| Gases (output) | Pipster gas API | Pipster gas API |
| Energy (input) | Team Reborn Energy | NeoForge energy capability |

Output ports only give out; the energy port only takes in.

## Tested combinations

Only Minecraft 1.21.1 has been tested, with one QuantaRift development jar per loader (no release yet). For each set of
partner mods, that jar was started as a dedicated server and as a client, and ran QuantaRift's automated game tests.

| Partner mods | Fabric 1.21.1 | NeoForge 1.21.1 |
|---|---|---|
| Jade 15.10.6 + CC: Tweaked 1.120.2 | server, client, game tests pass | server, client, game tests pass |
| QuantaVolt 1.0.0 | server, client, game tests pass (including the complex on QuantaVolt power) | server, client, game tests pass (including the complex on QuantaVolt power) |
| QuantaWorks 0.1.0 + QuantaVolt 1.0.0 | server and client pass; game tests not run* | server, client, game tests pass |
| without Pipster | refuses to start with the loader's dependency report, as intended | refuses to start with the loader's dependency report, as intended |

\* The Fabric jar of QuantaWorks 0.1.0 registers its own game tests, which need a QuantaWorks development test mod and
fail without it. That is a test setup question on the QuantaWorks side, not a compatibility problem; QuantaRift's game
tests with QuantaVolt run in the QuantaVolt row.

The game tests confirm that the Jade and CC: Tweaked integrations start; the tooltip lines and peripheral methods
themselves are not covered by an automated test. Minecraft 1.21.2 to 26.3: not tested.
