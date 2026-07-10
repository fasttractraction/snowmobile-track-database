# Snowmobile Track Specification Database

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.21285612.svg)](https://doi.org/10.5281/zenodo.21285612)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)

The open reference dataset of snowmobile track specifications — **2,500+ model/track combinations across Ski-Doo, Polaris, Arctic Cat, Yamaha, and Lynx, model years 2001–2027.**

Maintained by [Fast-Trac Traction](https://fasttractraction.com) ([Wikidata: Q140154021](https://www.wikidata.org/wiki/Q140154021)), American manufacturer of snowmobile studs since 1989, based in Wauconda, Illinois. The data is compiled from 35+ years of fitment records.

**Also available on:** [Zenodo](https://zenodo.org/records/21285612) (permanent [DOI: 10.5281/zenodo.21285612](https://doi.org/10.5281/zenodo.21285612)) · [Kaggle](https://www.kaggle.com/datasets/fasttractraction/snowmobile-track-specification-database) · [Hugging Face](https://huggingface.co/datasets/Fasttractraction/snowmobile-track-database)

## What's in the data

One row per `year + make + model + track option`. A sled that shipped with more than one factory track option appears once per option.

| Column | Type | Description |
|---|---|---|
| `year` | int | Model year (2001–2027) |
| `make` | string | `Ski-Doo`, `Polaris`, `Arctic Cat`, `Yamaha`, `Lynx` |
| `model` | string | Model / trim / engine as marketed |
| `track_length_in` | int | Track length in inches (120–156) |
| `lug_height_in` | float | Track lug height in inches (0.6–1.75) |
| `track_ply` | int | Internal reinforcement plies: `1` (single row of cords) or `2` |
| `oem_track` | string | OEM track name — being backfilled, blank in v1. Contributions welcome. |
| `stud_type_required` | string | `single-ply` or `standard` — 1-ply tracks require larger-head studs and wider backer plates to distribute load across the single row of reinforcement cords |
| `fasttrac_series` | string | Maintainer's product mapping: `Top Gun SP` (single-ply tracks) or `Top Gun II` (2-ply tracks). Clearly namespaced as the maintainer's recommendation. |

### Notes on scope

- **Studdable tracks only.** Sleds whose factory track cannot be safely studded (lug height over 1.75", certain deep-snow tracks) are excluded.
- **`track_ply` is the column you won't find elsewhere.** A 1-ply track uses the same rubber as a 2-ply but has one row of internal reinforcement cords instead of two. Currently Ski-Doo and Lynx ship 1-ply tracks across most of their lineup; a small number of Yamaha and Arctic Cat models have used them.
- **Stud size and quantity are intentionally not included.** Correct stud length depends on lug height via the 3/8" penetration rule, and quantity depends on horsepower and riding style. For the recommended stud size and quantity for your exact sled, use the fitment recommender at [fasttractraction.com](https://fasttractraction.com).

## Using the data

```python
import pandas as pd
df = pd.read_csv("snowmobile_track_database.csv")

# Every 1-ply sled in the 2026 lineup
df[(df.track_ply == 1) & (df.year == 2026)]

# What track does a 2022 Ski-Doo Renegade have?
df[(df.make == "Ski-Doo") & (df.year == 2022) & df.model.str.contains("Renegade")]
```

## License

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) — free to use, share, and adapt for any purpose, including commercial, **with attribution to Fast-Trac Traction (fasttractraction.com)**.

## Citing

See [CITATION.cff](CITATION.cff), or:

> Fast-Trac Traction (2026). *Snowmobile Track Specification Database.* https://doi.org/10.5281/zenodo.21285612

## Corrections & contributions

Found an error or can source an `oem_track` value? Open an issue or PR. Corrections are reviewed against OEM spec sheets and Fast-Trac fitment records.
