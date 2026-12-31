# Panola Mountain Banding Station

Data analyses and visualizations for Panola Mountain Banding Station live here.

## Contents

- `index.html`: web page - currently holds Adopt a Net Lane (may change later)
- `reports/swsp_fidelity.Rmd`: Swamp Sparrow site fidelity within and between seasons
- `reports/pano_burn.Rmd`: bird captures after the fall prescribed burn
- `reports/burn_edge.csv`: location of the burn edge, used by `pano_burn.Rmd`
- `reports/swsp_fidelity_boot.rds`: saved bootstrap results, used by `swsp_fidelity.Rmd` (rebuilt automatically when the data or model change)

## Running the reports

Two files are needed that are not in this repository. Save them in the `reports` folder:

- `pano_data.xlsx`: the banding, net effort and weather data - available in the Panola folder.
- `IBP-AOS-list26.csv`: the list of bird species codes, from the [Institute for Bird Populations](https://www.birdpop.org/pages/birdSpeciesCodes.php) (only for `pano_burn.Rmd`). Save it under this exact name

Install the R packages:

```r
install.packages(c("tidyverse", "readxl", "hms", "scales", "marked", "lme4",
                   "ggiraph", "ggrepel", "leaflet", "htmltools",
                   "rmarkdown", "knitr", "bookdown", "secr"))
```

Open Rmd files in RStudio and knit.
