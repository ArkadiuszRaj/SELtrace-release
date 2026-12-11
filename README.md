<p align="center"><img src="logo.png" alt="SELtrace, PCB Design Studio" width="600"></p>

# SELtrace

Schematic capture, PCB layout and PCB analysis with a headless core. The core is a C++23
library driven by commands; the command line, an MCP server for agents and a browser UI are
equal clients of the same commands. SELtrace is the hardware part of the SEL tools
(SafeEmbeddedLibrary, SELforge, SELect).

Status: stages E0 to E8 of the plan are done; E9 (using the board) has its steps done, and E10 (every
gap of the comparison of 2026-12-06, high-speed boards included) is done: its first group, on every board — fanout,
loop removal, a live length gauge, net colours, net ties and test points with a report — is done, and so is its second,
the exchange with mechanical CAD and the factory — DXF import, IDF export, angular and radial dimensions and the fabrication drawing, and its third,
the schematic — cross references between sheets, a symbol from a pasted pin table, two versions of a project compared
and reusable blocks with their board fragment, and its fourth, DDR — pin pairs on fly-by nets, the pins' package
lengths and the vias' lengths along Z, XNETs through series parts, length and delay rules with offsets to a
reference, and the phase of differential pairs with its tuning, and its fifth, SERDES — backdrilled via stubs with
their drill files, unused inner pads left out, antipads with a pair's shared oval, via structures with return vias
put at a change of layer, a crosstalk rule by parallel length and gap, and any-angle and wavy routing, and its sixth,
part data — a component's lifecycle and approved alternates, warned of by ERC and the BOM and offered by the supplier
check, where a component is used across projects and blocks, and libraries of a database table (CSV, TSV, JSON or an
SQLite database read by SELtrace's own reader). The core opens KiCad 10 projects
(and imports Altium, OrCAD, IPC-2581 and Allegro), fills zones and runs the EMC review;
SELtrace's own projects are edited by commands: libraries, schematic capture, annotation, ERC,
variants, BOM, board layout with interactive routing and an own autorouter for boards of 2 to 4 layers
(stage E11: rules, differential pairs, length rules and an EMC cost in the search, rip-up and retry, tidying;
measured on the corpus, it leaves a few nets of a dense board to route by hand), DRC, manufacturing outputs and export to
KiCad, with transactions, undo, a journal and atomic saves. Analyses: impedance, DC drop,
temperature, SPICE simulation, signal and power integrity, 3D and STEP. `seltrace-gui` shows and
edits it all in the browser, also by touch, and an agent can work in the open application
through the MCP bridge. Open items are in docs/TODO.md.

## Quick start

```sh
make test                  # the core and the viewer built, all tests
make packages              # .deb, AppImage, Windows zip and installer in artefacts/
```

Or CMake alone:

```sh
cmake --preset gcc-debug && cmake --build --preset gcc-debug
build/gcc-debug/apps/seltrace/seltrace new demo --name "Demo board"
build/gcc-debug/apps/seltrace/seltrace inspect demo
build/gcc-debug/apps/seltrace/seltrace commands
```

The viewer (docs/GUI.md), with Node.js 20+:

```sh
make run DIR=tests/corpus/hapla/app/ctrl/hw
```

As an MCP server for an agent:

```json
{"mcpServers": {"seltrace": {"command": "seltrace", "args": ["mcp", "--root", "/path/to/boards"]}}}
```

## Documents

| document | contents |
|---|---|
| docs/PLAN.md | goals, findings from KiCad, Altium and OrCAD X, architecture, stages |
| docs/REQUIREMENTS.md | use cases and requirements |
| docs/FORMAT.md | file format, version 0 |
| docs/PROTOCOL.md | service protocol between the local service and the core |
| docs/CLI.md | command line, exit codes, MCP server |
| docs/commands.md, docs/polecenia.md | every command: menu, what to type, questions, parameters (made from the catalog) |
| docs/GUI.md | the viewer: local service and browser page |
| docs/testy-manualne.md | manual test plan (Polish): use cases per workflow, mouse and touch, coverage of the requirements, functional gaps |
| docs/DEVELOPMENT.md | layout, build, tests, conventions, dependencies |
| docs/TODO.md | known bugs and gaps outside the current plan step |
| docs/POROWNANIE.md | features and everyday use against Altium Designer, OrCAD X and KiCad; the gaps in order |
| docs/ANALIZA_ALTIUM_ORCAD.md | a review of the code against Altium Designer and OrCAD/Allegro (at commit `b532612`): the list of errors and risks that later corrections start from |

The family's interface manifest and the window code its programs share live only in
View-Launcher: [docs/manifest-interfejsu.md](https://github.com/ArkadiuszRaj/View-Launcher/blob/main/docs/manifest-interfejsu.md)
and [shell/](https://github.com/ArkadiuszRaj/View-Launcher/tree/main/shell) (described in its
`README.md`). SELtrace keeps no copy of either; see docs/DEVELOPMENT.md.

## Licence

Copyright (c) 2026 Arkadiusz Raj, hijax_pl. All rights reserved (LICENSE).
Vendored dependencies keep their own licences (third_party/manifest.json).
