# Doughnut of Social and Planetary Boundaries: Reproducing a Nature Paper in Python

Reproduction of the main tables and figures of **Fanning, A. L. and Raworth, K. (2025), "Doughnut of social and planetary boundaries monitors a world out of balance", *Nature* 646, 47-56** ([doi:10.1038/s41586-025-09385-1](https://doi.org/10.1038/s41586-025-09385-1)), using Python (pandas, Altair, Matplotlib, Plotly).

Project for the course *Python for Analytics and AI*, MSc in Business Analytics, Athens University of Economics and Business (AUEB).

## About the paper

The Doughnut framework combines a **social foundation** (minimum standards everyone should reach, such as food, health, education, energy and political voice) with an **ecological ceiling** (planetary boundaries that should not be exceeded, such as climate, nutrients, biodiversity and chemical pollution). The paper turns the Doughnut from a one-year snapshot into an annual monitor, tracking **35 indicators** of social shortfall and ecological overshoot between 2000 and 2022, and splits countries into three groups: the poorest 40%, the middle 40% and the richest 20%.

## What this project reproduces

| Part | Content |
|---|---|
| Q1 | Table 1: social foundation and its indicators of shortfall |
| Q2 | Table 2: ecological ceiling and its indicators of overshoot |
| Q3 | Trellis plot: ecological overshoot by country group (Bottom-40, Middle-40, Top-20), 2017 |
| Q4 | Trellis plot: social shortfall by country group, 2022 |
| Q5 | "Sandwich" plot: change in shortfall and overshoot between 2000 and 2022 |
| Q6 | Doughnut plot: ecological overshoot and social shortfall in 2022 |

Each section of the notebook contains the code and a written interpretation of the results.

## Selected figures

**Doughnut plot (2022)**

![Doughnut plot](figures/doughnut_plot.png)

**Ecological overshoot by country group (2017)**

![Ecological overshoot](figures/ecological_overshoot.svg)

**Social shortfall by country group (2022)**

![Social shortfall](figures/social_shortfall.svg)

**Change in shortfall and overshoot, 2000 to 2022**

![Sandwich plot](figures/sandwich_plot.svg)

An interactive version of the doughnut plot is available in `figures/doughnut_plot.html` (download the file and open it in a browser).

## Main findings (from the notebook)

- **Ecological overshoot worsened across the board** between 2000 and 2022. The largest escalations are in climate indicators (CO2 concentration and radiative forcing), followed by nutrient pollution, with chemical pollution and biodiversity loss also at high levels. Ozone depletion is the main exception, with relative stabilisation.
- **Social shortfall improved for most indicators.** Of the 21 social indicators examined, 17 improved, 3 deteriorated and 1 stayed unchanged. Examples of improvement: lack of health services (79% to 28% shortfall), lack of internet access (94% to 36%), under-5 mortality (75% to 43%) and lack of clean cooking fuels (60% to 26%).
- **Some indicators moved in the wrong direction:** food insecurity (22% to 29%), population living under autocratic regimes (47% to 71%) and lack of social support (20% to 23%).
- **Overshoot is concentrated in high-income groups.** In the 2017 trellis plot, the Top-20 group shows the highest overshoot across all six ecological footprints, with the carbon footprint around ten times the boundary and the phosphorus footprint close to four times. The Bottom-40 group stays well within most boundaries.

For context, the paper itself reports that the richest 20% of countries (15% of the global population) account for more than 40% of annual ecological overshoot, while the poorest 40% (42% of the population) experience more than 60% of the social shortfall.

## Repository structure

```
doughnut-social-planetary-boundaries/
├── README.md
├── requirements.txt
├── doughnut_assignment.ipynb
├── data/
│   ├── 11_20250127-grpDataAndShares.csv
│   ├── 2_20241226_ecoData.csv
│   ├── 4_20250108_doughnutData-boundaries.csv
│   └── 5_20250108_doughnutDat-boundariesRatios.csv
└── figures/
    ├── doughnut_plot.html
    ├── doughnut_plot.png
    ├── ecological_overshoot.svg
    ├── sandwich_plot.svg
    └── social_shortfall.svg
```

## How to run

1. Clone the repository or download it as a ZIP.
2. Install the dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Start Jupyter from the **project root** and open the notebook:
   ```bash
   jupyter notebook doughnut_assignment.ipynb
   ```
4. Run all cells. The figures are saved to `figures/`.

Note: Altair needs `vl-convert-python` (included in `requirements.txt`) to export SVG files.

## Data and attribution

The CSV files in `data/` were provided as part of the course material and contain the data behind the paper's tables and figures. The original sources are described in the paper's *Data availability* statement and its Supplementary Data.

The paper is published open access under the [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/) license. All credit for the framework, indicators and data belongs to the authors. If you reuse this repository, please cite the original paper:

> Fanning, A. L. & Raworth, K. Doughnut of social and planetary boundaries monitors a world out of balance. *Nature* 646, 47-56 (2025). https://doi.org/10.1038/s41586-025-09385-1

## Tools

Python, pandas, NumPy, Altair, Matplotlib, Plotly, Jupyter.
