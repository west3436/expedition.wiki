# Changelog

## 0.1.0

The first playable pre-release, on [GitHub Releases](https://github.com/west3436/expedition/releases/tag/v0.1.0). For Minecraft 1.21.1 on NeoForge 21.1.264 or newer. Needs [ZAS³](https://github.com/west3436/zas-cubed/releases) 1.3.0 or newer; [SS13 Framework](https://github.com/west3436/ss13-framework) 0.3.0 is inside Expedition's jar. Until 1.0, a new minor version may break the API and the planet file format.

### Ships

- **Shuttle Computer.** Set a ship's box round what you built, and plot a trip. Craft one, or build it as a computer in an SS13 Framework computer frame with a Shuttle Computer Board. The first player to open a built computer owns it; only the owner or an operator may launch.
- **Gas thruster.** Burns hydrogen, methane or carbon monoxide from its tanks. A trip's thrust, mass and fuel come from the ship's blocks, each weighed from a data map.
- **Ship Hull and Composite Ship Hull.** SS13 Framework's welder cuts them apart, as it does other mods' walls.
- **Take off, cross in transit and land.** A ship leaves its planet, waits out the trip in the transit dimension and lands at its destination. Its cabin air goes with it, through ZAS³'s relocation.
- **Claims are honoured.** A ship is never moved into or out of land its pilot may not build on, whether spawn protection or a claim mod.
- `/expedition move` moves a box of blocks for operators, with a dry run.

### Planets

- **Planets are datapack files**: open air handed to ZAS³, gravity applied through SS13 Framework, ores from a composition table, mobs that live in the planet's air, and structure lists. `expedition:planet` is a simple terrain generator for them, and `/expedition planet validate` checks them. The worked example planet is in the repository.
- **The Overworld, the Nether, the End and the Moon** ship as planets. Space and transit are dimensions of their own, and each planet is drawn as a square image below a ship in Space.
- **Planet borders**, off by default, with void past them. See the README's [For server owners](https://github.com/west3436/expedition#for-server-owners).
- Server settings for the largest ship box, trip times, and turning off Nether and End portals.

### For mod developers

- **API 0.1.0**, `io.github.west3436:expedition-api`: planets (`Planets`, `Planet` and its parts) and Space and transit (`Space`, `Transit`). It depends only on Minecraft and NeoForge.
