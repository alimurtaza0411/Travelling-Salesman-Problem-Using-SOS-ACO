# Travelling Salesman Problem with a hybrid SOS-ACO

A C++ Ant Colony Optimisation (ACO) solver for the Travelling Salesman Problem, where **Symbiotic Organisms Search (SOS) tunes the colony's pheromone and distance weights (alpha, beta) while it runs**, plus local search on the best tour each iteration.

On five TSPLIB benchmarks, the hybrid with nearest-neighbour local search cut the average gap to the best-known tour from **3.8–10.5% (standard ACO) to 0.7–3.3%**.

## How it works
- **Baseline ACO** (Ant Colony System): ants build tours using pheromone^alpha × (1/distance)^beta, with local and global pheromone updates.
- **SOS-ACO**: each SOS "organism" is an (alpha, beta) pair with its own colony. Its fitness is the tour length that colony finds. Mutualism, commensalism and parasitism steps move the population toward the best organism.
- **Local search** on the iteration-best tour, in three variants:
  - nearest-neighbour reversal (a 2-opt-style move)
  - random 2-opt
  - ruin-and-recreate

## Results
Average gap to the best-known tour over 5 runs, taking the best of 6 iteration settings:

| Variant | eil51 | eil76 | kroA100 | ch150 | kroA200 |
|---|---|---|---|---|---|
| Hybrid SOS-ACO + nearest-neighbour LS | 2.6% | 3.3% | 1.4% | 0.68% | 1.1% |

Across instances:

| Variant | Gap range |
|---|---|
| ACO | 3.8–10.5% |
| SOS-ACO | 3.1–7.3% |
| SOS-ACO + 2-opt | 1.2–4.8% |

The trade-off is cost: SOS-ACO takes about 4–5x the time of plain ACO.

## Repository layout
- `Algorithms/` holds five standalone C++ programs: `aco.cpp`, `aco_sos.cpp`, `aco_sos_lo.cpp`, `aco_sos_2OPT.cpp` and `aco_sos_RR.cpp`.
- `Analysis/` holds Jupyter notebooks that compile and run each program on the TSPLIB instances, then compute gaps and runtimes.

## Run
```bash
g++ -O2 Algorithms/aco_sos_lo.cpp -o aco_sos_lo
./aco_sos_lo <tsplib_file> <iterations>
```
The input file has one `id x y` line per city.

## Collaborators
- Alimurtaza Mustafa Merchant
- Aprameya Dash
- Suyash Chintawar
