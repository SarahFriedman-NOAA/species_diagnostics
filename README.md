# Alaska Groundfish Survey Species QC & Plotting Tool

This R workflow queries NOAA AFSC Groundfish Assessment Program (GAP) survey data from Oracle (2000–present) to quickly verify species observations against historical distributions, check whether a voucher specimen is recommended, and inspect or predict species length–weight relationships.

## Project Structure

```
.
├── run.R                     # Master script: toggles, package loading, data prep, and plotting calls
├── code/
│   ├── functions.R           # Core functions: check_species(), to_vouch(), plot_species(), plot_length_weight()
│   ├── 00_download_data.R    # Downloads RACEBASE & RACE_DATA tables from Oracle to data/oracle/
│   └── 01_clean_data.R       # Cleans and joins tables into species, cruise, haul, catch, specimen, and cruise_haul_all
├── data/
│   └── oracle/               # Cached Oracle CSVs (created automatically)
└── plots/                    # Saved PDF figures (used when save_plot = TRUE)
```

## Requirements

* **R** (4.1+ recommended)
* **CRAN packages** (auto-installed by `run.R` if missing): `tidyverse`, `janitor`, `cowplot`, `mgcv`, `here` (plus `RODBC`, `maps`, and `mapproj` for Oracle queries and mapping)
* **Internal package / script** (required only when downloading fresh Oracle data): `gapindex` (`gapindex::get_connected()`) or a local `ConnectToOracle.R` script

## Configuration & Usage

Open the project from the **project root**, adjust the toggles at the top of `run.R`, and run the script:

* `use_cached` (`TRUE` / `FALSE`):
  * `TRUE` — reuses CSVs already present in `data/oracle/` (only downloads missing tables).
  * `FALSE` — forces a fresh download of all Oracle tables.
* `save_plot` (`TRUE` / `FALSE`):
  * `TRUE` — saves `plot_species()` output as a PDF to `plots/<family>_<species>_<date>.pdf`.
  * `FALSE` — displays plots interactively without saving.

## Pipeline Overview

1. **Download (`code/00_download_data.R`)**
   Queries `RACEBASE.HAUL`, `RACEBASE.SPECIMEN`, `RACEBASE.SPECIES`, `RACEBASE.CATCH`, `RACEBASE.SPECIES_CLASSIFICATION`, `RACE_DATA.V_EXTRACT_FINAL_LENGTHS`, `RACE_DATA.RACE_SPECIES_CODES`, and `RACE_DATA.V_CRUISES` from Oracle and writes them to `data/oracle/`.

2. **Clean & Join (`code/01_clean_data.R`)**
   * Standardizes select species names and assigns broad taxonomic groups (`fish`, `invert`, `mammal`).
   * Filters cruises to 2000 onward across GAP survey definitions (`AI`, `GOA`, `EBS`, `BSS`, `NBS`) and keeps valid abundance hauls (`abundance_haul == "Y"` and `performance >= 0`).
   * Builds `specimen` and `cruise_haul_all` tables for downstream plotting.

3. **Interactive Verification & Plotting (`code/functions.R`)**
   * **`check_species(sp)`**: Fuzzy-matches a common or scientific name against the database. If no exact match is found, prints the closest candidates and prompts you to select a row number.
   * **`to_vouch(x)`**: Evaluates occurrence frequency over the past 10 years and flags `"voucher recommended"` for rare species.
   * **`plot_species(sp, lat, long, depth, length, weight)`**: Produces a two-panel figure:
     * *Top:* Regional density curves for length (mm), depth (m), and weight (kg), with red vertical reference lines for any supplied values and a voucher recommendation subtitle.
     * *Bottom:* Pacific-centered Alaska occurrence map (`GOA`, `AI`, `BS`) colored by year, with an optional red point for a supplied `lat`/`long`.
   * **`plot_length_weight(sp, length, weight)`**: Plots specimen length (mm) vs. weight (kg) with a GAM smooth (`mgcv::gam`):
     * Supply **only `length`** or **only `weight`** to predict the missing value (printed to the console and plotted in red).
     * Supply **both** to plot the observed fish in blue against the historical curve.

## Examples

```r
# Compare an observed location against historical distributions
plot_species("longnose skate", lat = 57.4254, long = -173.5454)

# Compare depth, length (mm), and weight (kg)
plot_species("pacific cod", depth = 120, length = 650, weight = 3.2)

# Predict weight from a known length (mm)
plot_length_weight("pacific cod", length = 1130)

# Plot an observed length-weight pair against the GAM curve
plot_length_weight("pacific cod", length = 650, weight = 3.2)
```