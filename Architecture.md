<!-- owner: Automata | zone: technical | purpose: algorithm workspace layout: language workbenches and challenge organization -->

# Algorithm — Architecture

## Workbenches

Polyglot workspace. Each `algorithm-<lang>/` directory is a self-contained
workbench with its own README, toolchain, and tests.

| Workbench              | Language   | Toolchain                 |
| ---------------------- | ---------- | ------------------------- |
| `algorithm-cc/`        | C++        | CMake presets, clang-format |
| `algorithm-python/`    | Python     | uv / pdm                  |
| `algorithm-ocaml/`     | OCaml      | dune                      |
| `algorithm-elixir/`    | Elixir     | mix                       |
| `algorithm-javascript/`| TypeScript | vitest                    |

## Challenge Organization

Per-language `src/` directories hold implementations grouped by source and
year, for example `algorithm-cc/src/adventofcode2015/` and
`algorithm-cc/src/adventofcode2022/`, one file per puzzle with `_part_two`
variants. Puzzle inputs live under `algorithm-cc/share/<source><year>/<puzzle>/input`.

## CI

`.github/workflows/test.yaml` runs language test suites. The devenv shell
provides all toolchains. Enter it with `direnv allow` or `nix develop`.

## Contribution

Pull requests follow the org default template defined in
[shikanime-labs/.github](https://github.com/shikanime-labs/.github/blob/main/.github/PULL_REQUEST_TEMPLATE.md).
The repository carries no local template.

On bot-authored PRs the reviewer takes the lead: a bot author never
acts on review comments, so the verdict is applied at review time —
clean PRs merge, broken ones get fixed or closed — instead of
commenting and waiting. The doctrine lives in the repo
[`AGENTS.md`](https://github.com/shikanime-labs/algorithm/blob/main/AGENTS.md).
