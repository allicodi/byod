# BYOD: Build Your Own Dashboard

A beginner-friendly, hands-on lesson on building interactive dashboards in R with
**flexdashboard**, **plotly**, **DT**, and **Shiny**.

Developed by Allison Codi, MSPH (Emory University Rollins School of Public Health).
First presented at the RSPH Staff Connect & Learn seminar, December 10, 2026.

For a real-world example built with these tools, see the
[IPD co-etiology dashboard](https://allison-codi-co-etiology-dashboard.share.connect.posit.cloud/).

## Lesson contents

| File | Description | How to open |
|---|---|---|
| `01_flexdashboard_static.Rmd` | Part 1: layout syntax, value boxes, ggplot, plotly, and DT in a static dashboard | Click **Knit** |
| `02_flexdashboard_shiny.Rmd` | Part 2: adding Shiny inputs, `reactive()`, and `render*()` functions | Click **Run Document** |
| `03_BYOD_exercise.Rmd` | Hands-on exercise: build your own dashboard by completing the `TODO` chunks | Click **Run Document** |
| `simulate_data.R` | Creates the simulated practice dataset `data/ipd_sim.Rds` | `source("simulate_data.R")` |

## Getting started

1. **Download the lesson files.** Click **Code → Download ZIP** on this page, unzip
   the folder, and open it in RStudio (or clone the repository with git).
2. **Install the packages** (once):

   ```r
   install.packages(c("flexdashboard", "shiny", "ggplot2", "plotly", "DT",
                      "dplyr", "scales"))
   ```

3. **Create the practice data** from the project folder:

   ```r
   source("simulate_data.R")
   ```

4. **Work through the files in order:** Part 1, Part 2, then the exercise.

## About the data

All data in this repository are **simulated** for teaching purposes. The dataset
is modeled on the structure of an individual participant data (IPD) co-etiology
meta-analysis, but it contains no real participant data and should not be used to
draw any scientific conclusions.

## Sharing your dashboard

- **Static dashboards** (Part 1) knit to a single self-contained `.html` file that
  can be emailed or posted. Any data shown in plots or tables can be extracted from
  the file, so do not embed identifiable or restricted data.
- **Shiny dashboards** (Parts 2 and 3) need a server running R, such as
  [Posit Connect Cloud](https://connect.posit.cloud/). Content on free hosting plans
  is public; use an approved private option for sensitive data.

## Further resources

- [flexdashboard documentation](https://pkgs.rstudio.com/flexdashboard/)
- [Mastering Shiny](https://mastering-shiny.org/) (free online book)
- [Interactive web-based data visualization with R, plotly, and shiny](https://plotly-r.com/)
- [DT: an R interface to the DataTables library](https://rstudio.github.io/DT/)
