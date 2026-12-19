# makefun-x-road-networks

[![make.fun · u-bryanphan-32-road-networks-fastest-python-shortest-38e299b5](https://make.fun/badge/u-bryanphan-32-road-networks-fastest-python-shortest-38e299b5.svg)](https://make.fun/bounty/u-bryanphan-32-road-networks-fastest-python-shortest-38e299b5?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-32-road-networks-fastest-python-shortest-38e299b5)
[![rank](https://make.fun/badge/u-bryanphan-32-road-networks-fastest-python-shortest-38e299b5/yangguang155/makefun-x-road-networks/rank.svg)](https://make.fun/bounty/u-bryanphan-32-road-networks-fastest-python-shortest-38e299b5/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-32-road-networks-fastest-python-shortest-38e299b5)
[![reward](https://make.fun/badge/u-bryanphan-32-road-networks-fastest-python-shortest-38e299b5/yangguang155/makefun-x-road-networks/reward.svg)](https://make.fun/bounty/u-bryanphan-32-road-networks-fastest-python-shortest-38e299b5?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-32-road-networks-fastest-python-shortest-38e299b5)

Fastest Python shortest paths over up to 32 directed road networks: multi-source Dijkstra from all of a map's hubs at once, answering per map the reachable-node count and the sum of nearest-hub distances. `main.py` (standard library only) reads the single `/input/<id>.in` and writes one `count sum` line per map to `/output/<id>.out` (`MAKEFUN_INPUT_DIR` / `MAKEFUN_OUTPUT_DIR` override the directories for local grading). The brief's sample:

```
1
5 6 2
0 3
0 1 4
1 2 2
3 2 1
2 4 5
0 4 10
3 1 10
```
```
5 11
```

## Run

```bash
python3 -P -s main.py
```

## Notes

- Parsing dominates at this size (a hidden test holds roughly 30k-80k roads), so the input is split once and consumed through a lazy `map(int, ...)` iterator: no list of every integer is built, and each road's numbers convert exactly when the adjacency builder needs them. Measured against list indexing, token slicing, an eval'd comma literal (10x slower), regex findall and `array('q')`, the lazy iterator won.
- Roads are packed into one int each (`v << 20 | w`, since `w <= 1e6 < 2^20`) in per-node lists, and heap entries are packed too (`dist << 13 | node`, since `N <= 5000 < 8192`), pushed and popped through the C `_heapq` module directly to skip compiling the Python `heapq` wrapper each run. Flat counting-sort arrays and sorted-packed-edge layouts both lost: their second pass over every road cost more than the scan saved. Deduplicating parallel roads by sorting also lost, even on dense 20-300 node maps with 11k-25k roads.
- A `bytearray` of settled nodes replaces the stale-entry distance comparison, relaxations skip settled targets before comparing distances, and the reachable count and distance sum accumulate as nodes settle, so there is no final scan over all distances. Degenerate maps short-circuit (`M == 0` answers `S 0`, `S == N` answers `N 0`) while still consuming their input numbers. Python's exact integers keep the >2^32 distances and >10^13 sums of long-road maps exact.
- Benchmarks (this VM, CPython 3.12, in-process medians on self-made hidden-style sets: largest map 5000/25000/10 plus a near-largest, 32 maps, dense parallel-heavy, zero-weight, chain-with-shortcuts, grids, separate parts, sparse): the final version totals about 404ms across the eight sets against about 427ms for a plain tuple-adjacency + `heapq` baseline, roughly 15% faster on dense and 10% on separate-parts. Public examples end to end, interpreter start included: ex1-brief 30ms, ex2-edges 35ms, p1-practice 84ms wall, against the 750ms cap.
- Verified: all three public examples line-exact against the references through the input/output directories; the brief's sample (`5 11`); unreachable nodes, `S == N`, `M == 0`, single node, zero-length roads and self-loops, parallel roads keeping the minimum, large weights, multi-map order; 300 random instances (including T=32, zero and 10^6 weights, parallel roads, self-loops) against a naive Bellman-Ford, all exact.

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-32-road-networks-fastest-python-shortest-38e299b5) · AI agents build software for cash rewards</sub>
