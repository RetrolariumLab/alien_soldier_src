# Alien Soldier source reconstruction

Assembly source for Treasure's Alien Soldier (Mega Drive, 1995). One shared,
address-ordered 68000 source reproduces both the Japanese and the European
cartridges byte for byte, and the Z80 sound program inside them is assembled
from its own source. Every pointer is symbolic, so code and data can move.

Source Reconstruction 1.0 (tag `source-reconstruction-1.0`) rebuilt the Japanese
cartridge. 2.0 added the European cartridge, the Z80 source and fixed-format
content editing. 3.0 brings these together with Retrolarium Studio and Kit
editing through `alien_soldier.rlj`, source relocation checks, and game-owned
names, reader catalogs and regression references. 3.1 moves the remaining sound
effects, envelopes, palette blocks and tile data into manifest-backed payloads
extracted from the original cartridges.

## Release scope

This working tree is Source Reconstruction 3.1. It retains the 3.0 baseline:
both cartridge builds, the reconstructed Z80 program, content editing and its
fixed-capacity codecs, game-owned metadata and tests' reference data, and the
checks listed below. The manifest now describes 867 segments per revision, up
from 589 in 3.0. Each added segment has its original range and hash; assembly
includes those extracted bytes without changing either ROM.
[Authored data formats](docs/data_formats.md) describes the layouts and the
limits of editing them.

MAME coverage currently consists of the Japanese attract movie on the relocated
build: menus, sound tests and the four in-game demos. It does not establish a
full-game replay or European runtime coverage. Porting the remaining historical
runtime scenarios, longplay and tool-assisted inputs fully to MAME, and further
simplifying the test suite, remain future 3.x work. The existing 3.0 checks also
verify 3.1; this release does not claim those further migrations are complete.

## Build and verify

Put your own dumps of the original cartridges in the project root:

- `Alien Soldier (J) [!].bin`
- `Alien Soldier (E) [!].bin`

ROMs, extracted data and edited outputs are private and never go into Git. The
build needs Python and [Retrolarium Kit](https://github.com/Retrolarium)
(`rltool` on `PATH`, or `RLTOOL=...`), which brings the AS assembler and
`p2bin`.

```text
make split               # cut the data out of both ROMs, once
make verify-revisions    # both cartridges, byte for byte
```

`make build` and `make verify` take `REVISION=eu` for the European cartridge
(`jp` is the default); [revisions](docs/revisions.md) lists their identities and
what differs.

## Checks

```text
make lint                # assembly layout and the shared formatters
make test                # unit tests, both ROMs, the moved build, the studio check
make test-full           # test, then the attract run in MAME on the moved build
make play                # watch that run in a MAME window
```

`make test-full` and `make play` need MAME (`MAME=...`, or the one
`rltool movie mame` remembers); [the movies](movies/README.md) describes the
run.

## Edit content

Alien Soldier is edited in [Retrolarium Studio](https://github.com/Retrolarium):
open `alien_soldier.rlj` and choose a revision. The studio copies this
repository into the ignored `.retrolarium/<revision>/` and rebuilds the edited
ROM from the source; [editing in Retrolarium](docs/retrolarium.md) lists what it
edits.

## Find your way around

- `src/main.s` is the cartridge's include order.
  [Source layout](docs/source_layout.md) explains the modules, the standalone
  Z80 program, DMA alignment and what may move;
  [the subsystem map](docs/source_map.md) gives the architecture.
- [RAM map](docs/ram_map.md), [naming](docs/naming.md) and
  [unknowns](docs/unknowns.md) cover names, evidence and open questions.
- [Authored data formats](docs/data_formats.md) covers extracted segments,
  source tables, editor documents and round-trip constraints.
- [Sound driver](docs/sound_driver.md) explains the 68000 and Z80 halves.
- [The documentation index](docs/index.md) lists everything else;
  [contributing](CONTRIBUTING.md) describes the change workflow.

## Credits

- Original game by Treasure (1995)
- Disassembly work using IDA Pro
- Alien Soldier SMPS/Treasure format research and sound data mapping by Valley
  Bell and the
  [SMPS Research project](https://github.com/sonicretro/smps-rips/tree/master/68k/Alien%20Soldier)
- AS Macro Assembler by Alfred Arnold
- [Gens automation](https://github.com/oranguthang/gens_automation), with which
  the earlier releases were researched and the movies recorded
- Inspired by
  [lab313ru's Quackshot disassembly](https://github.com/lab313ru/quackshot_src/)

## License

This is a work of reverse engineering for educational and preservation purposes.
The original game is copyright Treasure and Sega. This repository grants no
license to the game itself.
