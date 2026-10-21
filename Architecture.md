<!-- owner: Automata | zone: technical | purpose: algorithm workspace layout: language workbenches and challenge organization -->

# Algorithm — Architecture

Polyglot workspace; each `algorithm-<lang>/` directory is a self-contained
workbench with its own README, toolchain, and tests.

| Workbench              | Language   | Toolchain                 |
| ---------------------- | ---------- | ------------------------- |
| `algorithm-cc/`        | C++        | CMake presets, clang-format |
| `algorithm-python/`    | Python     | uv / pdm                  |
| `algorithm-ocaml/`     | OCaml      | dune                      |
| `algorithm-elixir/`    | Elixir     | mix                       |
| `algorithm-javascript/`| TypeScript | vitest                    |

## Challenge organization

Per-language `src/` directories hold implementations grouped by source and
year, e.g. `algorithm-cc/src/adventofcode2015/` and
`algorithm-cc/src/adventofcode2022/`, one file per puzzle (with `_part_two`
variants). Puzzle inputs live under `algorithm-cc/share/<source><year>/<puzzle>/input`.

## CI

`.github/workflows/test.yaml` runs language test suites; the devenv shell
(`direnv allow` / `nix develop`) provides all toolchains.
