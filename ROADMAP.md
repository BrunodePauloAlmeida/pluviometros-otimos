# Roadmap

## Where this is going

A gauge-network design tool for Rio that says where each new gauge should go and what each existing one is worth, with guarantees.

## Constraints

- The workspace desktop has no internet. Gauge tables are exported and uploaded in a session; tests start on generated rain fields with known covariance.
- No terrain data: candidate sites and flood-prone areas come from the master data (bairros, streets, zoning) and are stated as assumptions.
- No machine learning.

## Phases

### 1. Storms and variograms
- [ ] Storm catalogue from the readings (dry-gap rule)
- [ ] Empirical variograms per storm; fitted models; storm types
- [ ] Generated rain fields with known covariance to test fitting

### 2. Objective
- [ ] Kriging variance of bairro totals, averaged over storms
- [ ] Fast incremental updates when a gauge is added or removed
- [ ] Direct implementation as the reference

### 3. Greedy with guarantees
- [ ] Lazy greedy over candidate sites
- [ ] Submodularity ratio measured on the real objective; the bound that follows, reported per run
- [ ] Candidate sites from the master data (public land, schools, parks), stated as assumptions

### 4. Exact optimisation
- [ ] Mixed-integer model for small regions
- [ ] Comparison of greedy and exact optima

### 5. Removal and relocation
- [ ] Value of each existing gauge; local search for moves; bounds

### 6. Robustness and page
- [ ] Results across variogram fits and storm subsets
- [ ] Map: current gauges, proposed sites, change in uncertainty by bairro

## Done means

- On generated fields, variogram fits recover the known range and sill within 10% in 90% of 1,000 trials.
- Incremental variance updates equal the direct implementation on 10,000 random networks, to 1e-9.
- The greedy network is within 2% of the exact optimum on 200 small regions. Every run reports its submodularity ratio and the bound that follows from it.
- Leaving real gauges out: adding the 10 greedy gauges, then predicting each hidden real gauge's storm totals, lowers the mean error by at least 15% against adding 10 random gauges. Reported over the 200 largest storms.
- A full city run over the whole catalogue takes under 20 minutes; same inputs, same outputs.

## Open decisions

- Which bairros or areas weigh more (population, flood history).
- Candidate site rules.
- Storm subset: all storms, or only those above a threshold.
- Whether the four networks are treated as equal in quality.

## Later

- Gauges for specific uses (landslide alarms, bus operations).
- Radar data, if it becomes available.
