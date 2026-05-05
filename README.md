# Final Project: Alcohol‑Involved Fatal Crashes by Gender (1982–2023)
This repository contains the complete final analysis, notebook, figures, and requirements for the Milestone 02.

## Research Question
How have alcohol‑involved fatal crashes (BAC ≥ 0.01 and BAC ≥ 0.08) changed over time for male and female drivers from 1982 to 2023? Has the gender gap in alcohol‑related fatal crashes widened, narrowed, or remained stable?

## Data Source
National Highway Traffic Safety Administration (NHTSA) Traffic Safety Facts Annual Report Table 16: Drivers in Fatal Crashes by Blood Alcohol Concentration (BAC) and Sex, 1982–2023.

## Repository Contents
- analysis.ipynb — Jupyter notebook containing the full analysis
- requirements.txt — Python packages needed to run the notebook
- data/ — cleaned dataset used in the analysis
- figures/ — exported visualizations (line chart and decade bar chart)
- README.md — project overview and instructions

## Methodology
This analysis uses NHTSA Table 16 to examine long‑term trends in alcohol‑involved fatal crashes among male and female drivers.

### Steps performed in the notebook:
1. Loaded and inspected the dataset
2. Cleaned and prepared variables (including decade grouping)
3. Created a line chart showing male vs. female BAC ≥ 0.01 and ≥ 0.08 involvement from 1982–2023
4. Created a decade‑level bar chart comparing average BAC ≥ 0.08 involvement for males and females
5. Interpreted trends and changes in the gender gap over time

## How to Run the Notebook
Install the required packages: pip install - r requirements.txt
Open the notebook: jupyter notebook analysis.ipynb
Run all cells from top to bottom

## Findings Summary
The visualizations illustrate how alcohol‑involved fatal crashes have changed over four decades for male and female drivers. The line chart highlights year‑to‑year trends and the relative size of the gender gap, while the decade‑level bar chart smooths fluctuations to show broader patterns in high‑BAC fatal‑crash involvement.