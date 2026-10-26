# Supported Versions

QuantaRift 0.1.0 has one file per loader and Minecraft version; a few files cover two neighbouring versions. Such a
file is offered only because that very file (same checksum) was started and tested **unchanged on each version
it lists**. There is no file that claims an open range.

**Required on every version:** pipster, on Fabric the Fabric API.

## Which file do I need?

| Minecraft | Fabric | NeoForge |
|---|---|---|
| 1.21.1 | not released | not released |

Checksums of all files: `SHA256SUMS` next to the files of each release.

## What "tested" means

For every version above, the exact file from the table

* started a dedicated server and a client (the client also entered a world),
* ran all automated game tests of the mod (structures, machines, energy, fluids, gases, saving and loading),
* ran again together with each supported mod listed below that exists for that version.

Manual play tests are listed separately in the release notes; not every combination was played by hand.

## Exact versions used in testing

| Minecraft | Fabric Loader | Fabric API | NeoForge | Required mods |
|---|---|---|---|---|
| 1.21.1 | 0.19.5 | 0.116.17+1.21.1 | 21.1.252 | 1.1.0 |

## Integrations

All integrations are optional: the mod never requires these mods and only switches the integration on when the
mod is installed. ✓ = tested with the released file and the partner version shown (S = server, C = client with a
world, G = game tests); "blocked" = the partner mod itself fails on that version (reason in the notes); "–" = not
tested on that version (usually: the partner mod has no release for it).

### Fabric

| Minecraft | jade | cc | quantavolt | quantaworks |
|---|---|---|---|---|
| 1.21.1 | not tested | not tested | not tested | blocked ¹ |

### NeoForge

| Minecraft | jade | cc | quantavolt | quantaworks |
|---|---|---|---|---|
| 1.21.1 | not tested | not tested | not tested | not tested |

¹ Notes:

* 1.21.1 Fabric, quantaworks: No GameTest run: the QuantaWorks 0.1.0 Fabric release jar registers its own GameTests (fabric-gametest entrypoint), which need QuantaWorks' dev-only test mod qw_testmod and fail without it (12 failures, none in QuantaRift; run 2026-10-25). QuantaRift's GameTests with QuantaVolt run in the group 'quantavolt'. On NeoForge only the quantarift GameTest namespace runs, so that cell keeps its GameTest run.

## Not released

These planned files did not pass the release check and are not offered: fabric-1.21.1, neoforge-1.21.1.
