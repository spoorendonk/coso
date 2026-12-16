# COSO — Combinatorial Structure-aware Optimization

> **This project is closed.** COSO was archived on 16 December 2026 and is no longer developed.
> The repository stays public and read-only; the closing note is on
> [#173](../../issues/173).
>
> - **Do not use the engines.** They are unfinished and wrong in places: routing returns
>   time-window violations as feasible ([#194](../../issues/194)), and scheduling aborts on any
>   instance with two or more jobs ([#188](../../issues/188)). See **Engine status** below.
> - **Why it closed.** Coding agents now write and patch a solver per problem, and typed models
>   over existing solvers already ship for routing and scheduling (`vrp-model`, PyJobShop). The
>   plugin protocol ([#176](../../issues/176)) and the benchmark infrastructure
>   ([#177](../../issues/177)) were never built, so no backend was wired and no result was
>   published.
> - **What is still worth reading.** The v1 scope rulings, which tie every declaration to the
>   benchmark instance field that demands it: [#200](../../issues/200) routing,
>   [#201](../../issues/201) network, [#202](../../issues/202) scheduling,
>   [#203](../../issues/203) rostering, [#204](../../issues/204) packing and
>   [#205](../../issues/205) lot sizing.
> - **Use instead.** [PyVRP](https://github.com/PyVRP/PyVRP) for routing,
>   [OR-Tools CP-SAT](https://developers.google.com/optimization) for scheduling and rostering,
>   [HiGHS](https://highs.dev) for lot sizing and packing as MIPs.

The text below is the README as it stood when the project closed.

COSO is two products, built together:

1. **The Model API.** You declare the problem — depots, clients, vehicles, jobs, machines, bins,
   products — and ask for a solution. One typed model per problem class, no LP/MIP flattening in the
   user's hands. The API is **backend-flexible by design**: the same declaration is meant to be
   solvable by COSO's own engine or by a plugged-in backend (PyVRP, OR-Tools CP-SAT, HiGHS, or one
   you supply). *The plugin protocol is not built yet* — see [#176](../../issues/176).
2. **The COSO engine.** A C++23 solver that exploits problem structure directly, with
   domain-specific local search, construction heuristics, and metaheuristics. It is the default
   where there is evidence it is the right choice, and a product in its own right.

> **Status:** early development. The charter and all open work live in GitHub issues — start at
> [#173](../../issues/173). `Model::solve()` is expected to change as the plugin protocol lands, so
> treat the snippets below as current, not stable.

## Quick Start

```cpp
#include "model/routing_model.h"

coso::RoutingModel m;
auto depot = m.add_depot(456, 320);
auto vtype = m.add_vehicle_type(4, {.capacity = {15}});
m.add_client(228, 0, {.demand = {1}});
m.add_client(912, 0, {.demand = {1}});
m.add_client(0,   80, {.demand = {3}});

auto result = m.solve(coso::TimeLimit(60));
```

```python
import coso

m = coso.RoutingModel()
depot = m.add_depot(456, 320)

vt = coso.VehicleTypeParams()
vt.capacity = [15]
vtype = m.add_vehicle_type(4, vt)

for x, y, d in [(228, 0, 1), (912, 0, 1), (0, 80, 3)]:
    cp = coso.ClientParams()
    cp.demand = [d]
    m.add_client(x, y, cp)

result = m.solve(coso.TimeLimit(60))
```

Or from a CVRPLIB file:

```cpp
auto result = coso::solve("X-n101-k25.vrp", coso::TimeLimit(60));
```

## Models

| Model | Problems |
|---|---|
| `RoutingModel` | CVRP, multi-dimensional CVRP, VRP with simultaneous pickup and delivery, TSP |
| `ScheduleModel` | JSP, FJSP, single-machine weighted tardiness |
| `RosteringModel` | Nurse rostering (NRP class) |
| `PackingModel` | Bin packing, vector bin packing, bin packing with conflicts |
| `NetworkModel` | Min-cost flow (single commodity) |
| `LotSizingModel` | CLSP (capacitated lot sizing) |

Python bindings currently cover `RoutingModel`, `NetworkModel`, and `LotSizingModel`.

What each model can declare is set by the v1 scope rulings, one per archetype, as the last comment
on each audit issue: [#200](../../issues/200) routing, [#201](../../issues/201) network,
[#202](../../issues/202) scheduling, [#203](../../issues/203) rostering, [#204](../../issues/204)
packing, [#205](../../issues/205) lot sizing. A declaration is in v1 only if a publicly downloadable
benchmark instance format carries that data — each ruling names the sets it verified and the
instance field behind every kept declaration.

```cpp
coso::NetworkModel m;
int s = m.add_node(5, "source");
int t = m.add_node(-5, "sink");
m.add_arc(s, t, /*cost=*/2, /*upper=*/5);
auto r = m.solve(coso::TimeLimit(10));
```

## Engine status

Deliberately unquantified: no gap, percentage, or instance count appears here until a verified
benchmark run backs it. That work is [#177](../../issues/177) and the per-model milestones.

| Engine | Status |
|---|---|
| **Routing** | Most mature, and narrower than the schema. What it enforces is demand against an N-dimensional vehicle capacity, minimising distance minus the prizes of served clients; it is validated against standard CVRP instances. Time windows are penalised but never enforced, so a violating solution comes back feasible ([#194](../../issues/194)); `RoutingModel::set_objective` declares minimise-distance (the default; distance minus the prizes of served clients), minimise-vehicles-then-distance, or maximise-prize-subject-to-budget ([#228](../../issues/228)). `Result::cost` is the declared objective, and `Result::distance`, `Result::prize` and `Result::num_routes` carry what each one is scored by. The search honours only the default; the other two are accepted and dropped ([#238](../../issues/238)). The schema is now the 13 slots [#200](../../issues/200) kept on benchmark evidence, so most of what [#196](../../issues/196) recorded as accepted-and-dropped has been cut rather than fixed. What remains declarable but unhonoured is `max_distance` and `max_duration` ([#194](../../issues/194)), and `ClientParams::required`, `add_request` and every depot after the first ([#196](../../issues/196)): accepted and dropped, as their header and Python docstrings say. |
| **Packing** | Functional — FFD construction with move/swap local search. |
| **Lot sizing** | Single-level CLSP only. Constructions (lot-for-lot, Silver-Meal, part-period balancing) plus a shift/merge/split descent — there is no fix-and-optimize anywhere in the tree. An instance whose only feasible plans build ahead of a capacity spike comes back infeasible ([#211](../../issues/211)). Multi-level lot sizing is no longer declarable — [#205](../../issues/205) cut `add_bom`. |
| **Network** | Target scope is **multi-commodity flow and network design** ([#184](../../issues/184)) — neither is implemented. What exists is a single-commodity min-cost flow solver, which is not a COSO target: that problem is solved. |
| **Scheduling** | **Nothing with two or more jobs solves at all**: `solve()` calls `construct_neh()`, which aborts the process ([#188](../../issues/188)), and an out-of-range declared machine can abort a single-job instance too ([#234](../../issues/234)). Construction-only otherwise (SGS / SPT dispatch) — the disjunctive-graph operators are not wired into `solve()` and carry the unsound cycle guard of [#185](../../issues/185). The schema is the shop archetype [#202](../../issues/202) kept on benchmark evidence, and it round-trips both surviving parsers field for field. |
| **Rostering** | Construction + VND. What is declared is enforced: [#203](../../issues/203) added `MaxWeekends` and horizon-scoped working-time bounds as hard constraints, and both reach `is_feasible()`. Cover is declared with its own under/over weights, or as hard ([#229](../../issues/229)); `parse_nrp` keeps SB-NRP's per-line weights. The constructions never exceed either bound and top each employee up toward the minimum; a minimum their top-up misses (greedy, then a budgeted search, [#260](../../issues/260)) leaves the roster infeasible, not falsely feasible ([#246](../../issues/246)). Replanning tops unlocked cells up the same way. **Not yet scored** — the BKS grading stays skipped until its bound is re-derived ([#239](../../issues/239)), and the working-time penalty is flat ([#235](../../issues/235)). |

## Tests and coverage

`ctest -L e2e-smoke` runs six end-to-end scenarios — **one per model type**, each a small toy
instance — plus four that assert a determinism check that cannot mean anything does not pass:
three not bounded by work, which the runner refuses before solving
([#209](../../issues/209)), and one whose solve never reaches its budget, which fails the check
([#219](../../issues/219)). It is a smoke gate: it proves the model → engine →
`Result` path runs. Only the routing scenario asserts `deterministic_work`, because only its
solve runs long enough for a work budget to stop it; the other five exit their algorithms in
a few dozen ticks. It is not variant coverage and not a benchmark.
Per-variant instances arrive with the per-model milestones (M1–M6 in [#173](../../issues/173)).

Benchmark executables (`benchmark_test`, `vrptw_benchmark_test`, `scheduling_benchmark_test`,
`rostering_benchmark_test`, `packing_benchmark_test`, label `benchmark`) run against instances
fetched by `tests/data/download_benchmarks.sh`. Their results are not published until they are
reproducible under [#177](../../issues/177).

## Canonical examples

One runnable C++ example per model family in `examples/canonical/`:
`routing_example.cpp`, `network_example.cpp`, `lotsizing_example.cpp`, `schedule_example.cpp`,
`rostering_example.cpp`, `packing_example.cpp`.

## Build

Requires C++23 and CMake 3.25+. TBB is optional (enables multi-threaded solving).

```bash
cmake -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build -j$(nproc)
```

## Test

```bash
ctest --test-dir build -j$(nproc)
```

## Python install

COSO is **not on PyPI yet** ([#217](../../issues/217)) — build from source for now:

```bash
cmake -B build -DCOSO_BUILD_PYTHON=ON && cmake --build build -j$(nproc)
```

Once published, the distribution will be `pycoso`:

```bash
pip install pycoso
```

**`pip install coso` does not install this project** — that name belongs to an unrelated package on
PyPI. The distribution is `pycoso`; the import package is still `coso`:

```python
import coso
```

## License

MIT — see [LICENSE](LICENSE).
