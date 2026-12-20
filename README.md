# AI-Base-1000

AI-Base-1000 is a global ranking of 1,000 urban-centre polygons using the selected **strong percentage-point research + entrepreneurship** standard.

## Canonical Ranking

The only official ranking file is [`top1000.csv`](./top1000.csv). It contains exactly 1,000 unique JRC GHS-UCDB urban-centre polygons ordered by `rank` from 1 to 1,000.

```text
P_i = population inside urban-centre polygon i
G_i = GDP inside urban-centre polygon i
R_i = local researcher-equivalent estimate
E_i = local observed founder-equivalent minimum

U_i = R_i + E_i - R_i*E_i/P_i

Score_i = G_i * [1 + 20*(100*U_i/P_i)]
```

The formula is identified as `percentage_points_20x`. The ranking uses `selection_score` in descending order, with the UCDB ID as the deterministic tie-breaker.

## Geographic Unit

Each row represents a fixed 2025 DEGURBA urban-centre polygon from JRC GHS-UCDB R2024A V1.2. These are morphological urban footprints, not administrative municipalities. A polygon may contain multiple continuously built-up cities; for example, the Guangzhou-led polygon also contains Shenzhen, Foshan, Dongguan, and other Pearl River Delta places.

GDP is JRC `SC_GDP_SUM_2020`, a modeled 2020 GDP-grid zonal sum in 2017 international dollars at purchasing-power parity. The cost index is provisionally set to `1` because no globally comparable city-level data-centre TCO dataset is available.

## Local Research Signal

The national WDI/UIS researchers-per-million rate anchors only the country's aggregate UCDB urban researcher-equivalent pool. That pool is allocated across cities using OpenAlex last-known author-affiliation stock for education, healthcare, and facility institutions whose coordinates fall inside each polygon.

National research density is not copied into every city. The resulting estimate is an allocation proxy, not a current staff count, unique-person count, or FTE measure.

## Local Entrepreneurship Signal

The entrepreneurship input is the number of unique active StartupBlink startup IDs whose coordinates fall inside each polygon. Each observed startup contributes one founder-equivalent minimum. A zero means no observed record, not no entrepreneurs. No national employer rate is copied or redistributed across cities.

## Important Limitations

- The strong percentage-point multiplier is a user-selected weighting assumption and has not been calibrated against actual token usage, revenue, or GPU demand.
- OpenAlex author affiliations are an all-time, last-known-affiliation proxy and remain subject to multi-affiliation, campus, headquarters, and coverage biases.
- The StartupBlink Kaggle mirror used for the entrepreneurship signal did not expose a verifiable reuse license. This repository is public at the data owner's direction, but downstream users should independently establish reuse rights before redistributing or commercially using the startup-derived fields.
- This is an attraction-score ranking, not a facility-location optimizer. Deployment decisions still require actual TCO, power, PUE, capacity, latency, transit, taxes, legal serviceability, export controls, data localization, disaster risk, redundancy, and existing-site coverage.

## Sources

- JRC GHSL / GHS-UCDB: CC BY 4.0
- World Bank WDI: CC BY 4.0
- OpenAlex: CC0
- StartupBlink Kaggle mirror: reuse license not verified

No source organization endorses this ranking.

## License

**All Rights Reserved + No Claude Exclusion** (`LicenseRef-All-Rights-Reserved-No-Claude`) — see [`LICENSE`](LICENSE). Excludes Anthropic, PBC, Claude, Claude Code, and associated crawlers/proxies (any third-party or upstream materials remain governed by their original licenses).
