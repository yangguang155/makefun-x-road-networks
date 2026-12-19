# Session note — 32 Road Networks: Fastest Python Shortest Paths

- Contest: "32 Road Networks: Fastest Python Shortest Paths"
- Slug: `u-bryanphan-32-road-networks-fastest-python-shortest-38e299b5`
- Repo: `yangguang155/makefun-x-road-networks`
- Contract (kit RULES.txt): `main.py`, Python 3.13, standard library only,
  reads `/input/<id>.in`, writes `/output/<id>.out`, one `count sum` line
  per map; 14 hidden tests, each roughly 30k-80k roads, 0.75s cap;
  least CPU (net of the null control) among entries passing every test wins.
  Entry fee verified null (free) in the requirements before building.

## Process

Quality gate v2 (code): two rounds of metric optimization with a percentile
estimate, correctness alone not accepted. Self-made hidden-style benchmark
sets (seed 42): largest map (5000 nodes / 25000 roads / 10 hubs plus a
near-largest), 32 maps, dense parallel-heavy (20-300 nodes, 11k-25k roads),
zero-weight, chain-with-shortcuts, grids, separate parts (mostly
unreachable), sparse. Every variant's output was checked byte-equal to the
baseline before timing (process_time medians, this VM, CPython 3.12).

Round 1 (structure): baseline tuple adjacency + `heapq` + iterator parsing;
packed-int roads/heap with list parsing; flat counting-sort arrays;
parallel-road dedup by sorting; list parsing with an index loop. Flat
arrays and dedup both lost (second pass over every road; dedup made dense
about 75% slower). Parsing was the largest single cost (about 20ms of 56ms
on the largest set); eval of a comma-translated literal took 238ms, regex
findall 34ms, `array('q')` 23ms — all rejected.

Round 2 (parsing + micro): lazy `map(int, data.split())` iterator consumption
beat list indexing and token slicing; a settled `bytearray` tied with the
stale-distance comparison and, with a settled-target guard on relaxations,
was marginally best overall (about 404ms total across the eight sets vs
about 427ms baseline; dense about 15% faster, separate-parts about 10%).
`divmod` decoding and `w << 13 | v` packing tied. Final: lazy iterator
parsing, roads packed `v << 20 | w`, heap entries packed `dist << 13 | node`
via the C `_heapq` module directly, settled bytearray with guard,
count/sum accumulated on settle, `M == 0` / `S == N` short-circuits.

Percentile estimate: the reference (multi-source `heapq` Dijkstra skipping
stale entries) ran 0.15-0.25s per hidden test on the graders; this entry
runs the public practice example end to end in 84ms wall on a slower local
VM and adds packed roads/heap, direct `_heapq`, lazy parsing and the
settled guard over the reference shape. Against a field whose median is a
plain tuple + `heapq` implementation, estimated around the 80-90th
percentile; against equally packed entries the gap is within noise. This
is an estimate, not a measured placing.

## Build / verification

Built locally in `~/workspace/makefun/entries/x-road-networks/` with four
files: `main.py` (stdlib only, docstring recording why each choice won),
`README.md` (make.fun badges for this slug and repo, sample, run
instructions, benchmark and verification notes), `LICENSE` (MIT), and this
`SESSION.md`.

Verified: public examples ex1-brief / ex2-edges / p1-practice end to end
through `MAKEFUN_INPUT_DIR` / `MAKEFUN_OUTPUT_DIR`, line-exact against the
references (30 / 35 / 84ms wall including interpreter start); the brief's
sample gives `5 11`; edge cases (unreachable nodes, `S == N`, `M == 0`,
single node, zero-length roads, self-loops, parallel roads, large weights,
multi-map order); 300 random instances including T=32 against a naive
Bellman-Ford, all exact.
