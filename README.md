# Pluviômetros Ótimos

**Where Rio should put its rain gauges. Sensor network design on real storms: which gauges to add, move or remove so that rain over every bairro is measured with the least uncertainty, with a proved bound or an exact gap on every answer.**

Rio has about 150 rain gauges in four networks, and the Alerta Rio network goes back to 1997. Gauges are not evenly useful. Some sit close together and say the same thing, while some hillsides and lowlands that flood have none nearby. Pluviômetros Ótimos treats gauge placement as an optimisation problem, driven by the storms that actually happened.

## The hard problem

1. **A spatial model of rain per storm.** For each historical storm, a variogram is fitted to the gauge readings. It says how quickly rain stops being correlated with distance, by storm type (convective, frontal), and it varies from storm to storm.
2. **The objective.** Kriging variance of rain totals over each bairro and over flood-prone areas, averaged over the storm catalogue and weighted by the population or area that matters. It is computed fast enough to evaluate thousands of candidate networks.
3. **Greedy with guarantees.** Adding gauges usually has diminishing returns. Where the objective is submodular, greedy is provably within (1 − 1/e) of the best placement. Kriging variance is only approximately submodular, so the project measures how far it is (the submodularity ratio) and reports the bound that follows on every run. Lazy evaluation keeps the greedy fast on thousands of candidate sites.
4. **Exact optimisation on small cases.** A mixed-integer model gives exact optima for small regions, used to check the greedy answers.
5. **Removal and relocation.** Which gauges add the least, and where moving one would gain the most: the same objective, solved with local search and bounds.
6. **Robustness and a page.** Results across variogram fits and storm subsets, and a map of current gauges, proposed sites and the change in uncertainty by bairro.

## How it is checked

- Variance computations are compared with a separate direct implementation.
- The greedy result is compared with the exact optimum on small regions, and its measured bound is reported on every run.
- Gains are checked by leaving real gauges out: when a gauge is hidden, does the new network predict its readings better than the old one?

Exact targets are in [ROADMAP.md](ROADMAP.md).

## Data

Open data of the City of Rio de Janeiro (Data.Rio), from the public BigQuery project `datario`:
- `clima_pluviometro` (Alerta Rio, community siren, Cemaden and INEA gauges and readings);
- `dados_mestres` (bairros).

The tables are exported and uploaded in a session; tests start on generated rain fields with known covariance.

## Rules this project follows

- No machine learning: geostatistics, submodular optimisation and integer programming.
- Every proposed network comes with its guarantee or its exact gap.

## Status

Starting point only. See [ROADMAP.md](ROADMAP.md) and [docs/research.md](docs/research.md).

## Built with

Python 3.12, NumPy, SciPy, HiGHS (`highspy`), FastAPI and a TypeScript map page.

## Setup

```bash
python3 -m venv .venv
. .venv/bin/activate
pip install -e ".[dev]"
pytest
```

## License

MIT. See [LICENSE](LICENSE).
