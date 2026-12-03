# Research notes

Facts measured on 2 December 2026 by querying the public BigQuery project `datario` (Data.Rio, City of Rio de Janeiro).

## Gauges (`clima_pluviometro`)

| Network | Gauges | Readings | Readings with rain | Period |
| --- | --- | --- | --- | --- |
| Alerta Rio, 15 min | 33 with readings (37 listed, 33 operating; elevation 0–355 m) | 29,345,149 | 1,229,309 | 1997 to June 2024 |
| Alerta Rio, 5 min | 33 | 2,735,284 | 59,615 | February to December 2024 |
| Community sirens | 83 listed | 8,086,582 | 324,098 | April 2011 to December 2024 |
| Cemaden | 28 listed (26 with readings) | 69,265 | 11,274 | December 2023 to April 2024 |
| INEA | 6 listed (5 with readings) | 10,515 | 774 | March to April 2024 |

- Some partitions are dated 2099, so the readings need cleaning before use.

## Methods (standard references)

- Kriging variance depends on gauge positions and the variogram, not on the readings themselves. That is why gauge placement can be optimised before any rain falls.
- Monotone submodular objectives: the greedy algorithm reaches at least (1 − 1/e) of the optimum (Nemhauser, Wolsey and Fisher, 1978). Reductions in kriging or posterior variance are a standard sensor-placement objective, and are often treated as approximately submodular.
