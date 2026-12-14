<!-- wcp: CLAUDE.md base=c649feea9014 type=cpp-python -->
<!-- wcp-declined: 996da8f2cf7d Communication Style -->
<!-- wcp-declined: 0c56c7b46579 Code Navigation -->
<!-- wcp-declined: aa64ca55c171 Development Workflow -->
<!-- wcp-declined: b95d9e68df99 Git Workflow -->
<!-- wcp-declined: 2b4541d688e6 Commit Messages -->
<!-- wcp-declined: a6e5ec6d33d8 CLAUDE.md Discipline -->
<!-- wcp-declined: 6e3ad83d1cb5 Complexity -->
<!-- wcp-declined: 1a2483f6e234 Plan Adherence -->
<!-- wcp-declined: e1a2b49b4c80 Reference Correctness -->
<!-- wcp-declined: 027569c8a6fc Common Mistakes -->
<!-- wcp-declined: a3f26c0f7cdd C++ -->
<!-- wcp-declined: 448be1202c3e CMake -->
<!-- wcp-declined: e9feadcddcb5 Testing (GoogleTest) -->
<!-- wcp-declined: a87ec66c5246 Python -->
<!-- wcp-declined: cc3df5ee540d Testing (pytest) -->
<!-- wcp-declined: 004504610dd6 Dependencies -->
<!-- wcp-declined: 69dc0f786da4 nanobind Bindings -->
<!-- wcp-declined: c4fc130d1235 Ownership and Lifetime -->
<!-- wcp-declined: cf8d0fc1773f Type Conversions -->
<!-- wcp-declined: 7e7de94f1273 Testing Bindings -->
<!-- wcp-declined: 9070a09f6181 LSP -->
# Project: COSO

Combinatorial Structure-aware Optimization: two products in one repo.

1. **The Model API**: declare-then-solve, one typed model per problem class. The same declaration is meant to be solvable by COSO's own engine or a plugged-in backend (PyVRP, OR-Tools CP-SAT, HiGHS, user-supplied). The plugin protocol is **not built yet** (#176).
2. **The COSO engine**: C++23 with nanobind Python bindings. Domain-specific local search, constructions and metaheuristics instead of LP/MIP flattening.

Direction and open work live in GitHub issues; the charter is #173. What each engine does today, and what it accepts and drops: `README.md`, **Engine status**.

Issues, reviews, pushing, scratch and runs follow wcp's shared and group rules. Where this file is more specific, it wins.

## Current phase: modelling first

**The model API is the work. The engine is not, right now.** What is designed, reviewed and gated is what a user can *declare*: the schema, its semantics, what a returned `Result` must carry, and what a backend has to promise. The engine is a reference implementation, useful for proving that a declaration is well-formed and round-trips.

**The engine is broken in places, and that is intentional.** Scheduling aborts on any instance with two or more jobs (#188), routing returns time-window violations as feasible (#194) and minimises distance whatever objective is declared (#238). These are filed and *not* blockers. In practice:

- An engine defect is **recorded**, not repaired, unless your issue asks for the repair. File it, cite it, carry on; never gate a modelling change, an audit or a spec decision on an engine fix.
- A model feature is **not** deleted because no engine implements it. Engine capability is evidence about an engine, never a verdict on the schema; benchmark evidence decides the schema (**Architecture**).
- A test may assert that a declaration is accepted and round-trips where no engine honours it; the engine-side assertion is `SKIP`-ed with its issue number.
- "It cannot be verified because the engine is broken" is no reason to reject a modelling issue. Verify the declaration instead.
- **The model API must never lie.** A declaration is accepted and honoured, or rejected with a clear error, or documented as accepted-and-dropped with its issue number. Silently ignoring what a user declared is the one defect that still blocks.

## Architecture

**The spec is the v1 scope rulings**, one per archetype: the comment headed `v1 scope ruling` on #200 routing, #201 network, #202 scheduling, #203 rostering, #204 packing and #205 lot sizing, **with any later comment that corrects it**. Each names the benchmark sets verified, the declarations kept (each with the instance-file field that demands it) and those cut, with reasons.

**The inclusion rule.** A declaration is in v1 only if a publicly downloadable benchmark instance format carries that data, so that a solver ignoring it reads the instance wrong. Not because it is standard, an engine implements it, or a paper describes it. To add one, find the instance file whose field demands it and say which.

**Variant verdicts are read, not reconstructed.** The variants are named in the `## Problem Catalog` of #132 routing, #133 rostering, #143 lot sizing, #150 scheduling, #161 network and #167 packing; #118 (routing) and #150 also carry attribute tables. Read the whole issue before ruling on a variant; labels invented from the README have given wrong verdicts twice.

**Reading an instance is not scoring it.** A model can declare an objective the engine does not optimise (#238, #239). A run that is not comparable to a published number is not evidence, and no result or gap is published anywhere, the README included, until a verified run backs it (#177).

Layers: **model** (`src/model/`, the public headers: six typed models, each compiled into an immutable `*Data` struct) → **engine** (`src/{routing,scheduling,rostering,packing,network,lotsizing}/`: each its own data, solution, constructions and operators) → **search** (`src/search/`: problem-agnostic ILS, GA/HGS, GLS, portfolio).

- **Routing is the reference architecture** for the other engines. `ProblemData` is struct-of-arrays with precomputed neighbour lists; nodes are numbered depots first, `0..n_d-1`, then clients, `n_d..n_d+n_c-1`.
- **Constraints are resources** attached to routes (`src/routing/resources/`), not code in the solution.
- **Work is counted in deterministic units** (`src/common/work_units.h`), so runs compare across machines without wall time.
- Network's target scope is multi-commodity flow and network design (#184); the single-commodity min-cost flow solver in the tree is not a COSO target.
- Python binds `RoutingModel`, `NetworkModel` and `LotSizingModel` only.

## Build & Test

`pre-push` runs these three blocks by tag: keep them executable as written, with nothing in them that is not a build dependency (so no pytest). On a shared machine, run them under its lock and job limit (group rules).

```clean
rm -rf build build-double
```

```build
cmake -B build && cmake --build build -j$(nproc) && cmake -B build-double -DCOSO_MEASURE=double && cmake --build build-double -j$(nproc)
```

```test
ctest --test-dir build --output-on-failure -j$(nproc) && ctest --test-dir build-double --output-on-failure -j$(nproc)
```

```bash
./build/tests/route_test "test name substring"    # one C++ test binary, one case
uv pip install -e '.[dev]'                        # Python bindings and dev tools, into .venv
.venv/bin/pytest python/tests -q                  # Python suite; not in the push gate
run-clang-tidy -p build                           # by hand before pushing C++; no hook runs it
```

- **After a change to `python/bindings.cpp`, re-run the `uv pip install -e`**: it snapshots `_coso` into site-packages, and the suite then stops at "stale or broken". With no bindings at all the suite skips itself and says so.
- Options: `-DCOSO_BUILD_PYTHON=ON|OFF` (default: on where the Python headers are found), `-DCOSO_USE_TBB=ON` (parallel solving), `-DCOSO_USE_CCACHE=OFF`.

**Both measure builds are gated.** `COSO_MEASURE` sets the type of routing distances, durations, time windows, budgets and search costs (`coso::Measure`, `coso::Cost`): `int` (default, fastest), `double`, or `int64` for scaled data that would overflow `int` (not gated). Compare measures and costs through `is_zero_excess`, `measures_match`, `costs_match` and `is_improving` (`src/model/types.h`), never with `==` or `< 0`: the double build needs it.

| Benchmark set | Published values | Build |
|---|---|---|
| CVRPLIB `EUC_2D` | nint arcs; the rounding belongs to the format | any |
| Solomon, Gehring & Homberger | one-decimal truncation, `floor(10 * d)`, times scaled by 10 (Solomon C101 = 827.3) | `int` |
| Chao TOP | three-decimal coordinates against `tmax` | `double` |

**VRPTW references come from CVRPLIB, not SINTEF** (Simon, on #200). The tree still holds SINTEF's double-precision values; #263 removes them, so add no more.

## Gates

The hooks in `.githooks/` are the only gate: there are no GitHub Actions workflows, and nothing re-checks a push afterwards. They call no wcp, so a clone without it is gated too, but **only once `cmake -B build` (or `wcp init`) has pointed `core.hooksPath` at them**. `commit-msg` and `pre-push` are wcp's, `pre-commit` is COSO's own.

| Hook | Runs |
|---|---|
| `commit-msg` | Conventional Commits, subject ≤ 72; refuses `fixup!`/`squash!` |
| `pre-commit` | formats and auto-fixes the staged files and re-stages them; then, for C++ or CMake changes, builds `build/` and runs ctest; for `.py` changes, pytest |
| `pre-push` | no merge commits on `main`, the review receipt, then the `clean`, `build` and `test` blocks in a fresh worktree at the pushed commit (skipped for docs only, but not for this file) |

- `pre-commit` takes tools from `.venv/bin`, then `PATH`, and names a missing one in its output: read it. Without a `build/` directory it skips the C++ tests. A file that also had unstaged changes is formatted but not re-staged.
- No hook runs `mypy --strict` or the full clang-tidy list. clang-tidy is at 0 findings; keep it there. Fix a new finding, or add its check to #190 and `.clang-tidy`'s off list if the tree cannot satisfy it yet.
- Any clang from 18 up works for both clang tools.
- **Never `--no-verify`** unless explicitly asked. Fix the cause, or change the hook deliberately and commit that.
- Leave the provenance lines (`wcp:`, `wcp-declined:`) at the top of this file and in the hooks: `wcp doctor` reads them. If `wcp` is not on PATH, say so; don't install it unasked.

## Git and Review

Trunk-based, linear history: commit to `main` and push when the gates pass. A feature branch is optional, short-lived, cut from an up-to-date `main` (never from another feature branch) and landed by rebase or squash. Commits: `type(scope): description`, saying **why**; types `feat`, `fix`, `refactor`, `test`, `docs`, `style`, `perf`, `chore`, `build`, `ci`.

Work issues one at a time: check it (when unclear, plan in a comment on it) → implement → gate and commit → review → record, push, close. A review reads commits, never uncommitted changes: one cold reviewer per round (`wcp review auto`; without wcp, a fresh subagent running `/code-review`), at most two rounds, fixes between them. The fix after round two is confirmed by that round's reviewer against its own findings (`git show <sha>`), not reviewed again. A real finding left over, or out of scope, becomes its own issue if it has a concrete failure scenario or a missing acceptance criterion; fix or drop nits.

Then, on a clean tree, record the receipt and push it with the commit, or `pre-push` refuses:

```sh
sha=$(git rev-parse HEAD)
git update-ref "refs/reviews/$sha" "$sha"
git push --atomic origin "$sha:refs/heads/main" "refs/reviews/$sha"
```

The receipt says that this commit was reviewed, on the word of whoever wrote it. A later commit needs its own. Commit nothing while a push runs.

**Issues:** label one you work on `session:<name>` (`wcp claim N` / `wcp release N`; without wcp, `gh issue edit N --add-label` / `--remove-label`), and take the label off when you stop or close it. Write issues to be picked up cold: self-contained, no local paths, stable links, code described by concept. Don't file small follow-ups; fix them inline or leave them. HTTPS remotes. A hygiene goal (`wcp hygiene`) is worked from its note: findings become issue edits or `tech-debt` issues, and nothing is fixed in the round.

## Code Standards

**C++23.** Format and naming are enforced by `.clang-format` and `.clang-tidy`; don't hand-format.

- Types `CamelCase`; functions, variables, parameters and namespaces `lower_case`; private and protected members `lower_case_`; compile-time constants `kCamelCase`. Two exceptions: enumerators that mirror an external spec or acronym stay upper-case (`EUC_2D`, `SPT`), and a bare capital is OR notation (`P` products, `T` periods).
- A reformat regroups includes and can expose a header that leaned on a transitive include.
- `#pragma once`; minimal includes in headers, forward-declare where possible.
- CMake: dependencies through `FetchContent`, marked `SYSTEM` so that their headers are not linted. Sources are listed in the root `CMakeLists.txt`; only `tests/` and `python/` have their own.

**Python.** `ruff` and `mypy --strict`, configured in `pyproject.toml`. Full annotations, built-in generics, `|` unions. Dependencies take `>=` floors; `ruff` is pinned exactly. Use `.venv/bin/`, never the bare `python`, `pip` or `pytest`.

**Bindings** all live in `python/bindings.cpp`, re-exported by `python/coso/__init__.py`. Default to nanobind-managed ownership; `nb::rv_policy::reference` only when C++ keeps ownership and the object outlives Python's reference; no raw pointer without a lifetime annotation. Test them from Python, round-trip where possible.

**Tests.** Catch2 v3, `<module>_test.cpp` under `tests/`, one executable per module, registered in `tests/CMakeLists.txt`; pytest in `python/tests/test_<module>.py`.

- A test for known-broken code is `SKIP`-ed with the issue number in the message, never deleted and never left failing.
- `e2e_smoke` runs one hardcoded toy instance per model type (`examples/e2e/e2e_runner.cpp`, `solve_once`); the scenario JSON only sets limits and checks. It is a smoke gate, not variant or benchmark coverage; `schedule_smoke` passes only because it has a single job (#188).
- A scenario asserting `deterministic_work` sets `"seconds": 0` and `work_units > 0`, and its solves must reach that budget, or the check fails as inconclusive (#209, #219). Only `routing_smoke` runs long enough to carry it.
- Benchmark tests (label `benchmark`) skip without the instances that `tests/data/download_benchmarks.sh` fetches.

## Working Style

- Don't over-engineer: no abstractions, features or error handling beyond the task, and no refactoring beside a fix. Comment only what isn't self-evident.
- Performance matters: profile before optimising, and don't trade it away for tidiness.
- Verify that an API exists before calling it.
- Follow the agreed plan; to change it, stop and say so. No TODOs or stubs unless asked.
- Implementing from a paper or reference code, match it exactly: no early exits, iteration caps or shortcuts that change behaviour unless asked.
- When this file misled you, fix it in the same commit. Keep it to what a fresh session needs and would not find quickly in the code or the README.
