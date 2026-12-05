# CISC7204 Assignment 01: King County Housing Analysis

Selected code from my submitted Assignment 01 final project (Module 06). This was a guided IBM Skills Network course exercise; the research prompt and dataset are not my original work. I am sharing my analysis code to demonstrate data cleaning, exploratory visualization, linear regression, pipelines, train/test evaluation, and Ridge regression.

## Data and question

The notebook uses the [King County house sales dataset supplied by IBM Skills Network](https://cf-courses-data.s3.us.cloud-object-storage.appdomain.cloud/IBMDeveloperSkillsNetwork-DA0101EN-SkillsNetwork/labs/FinalModule_Coursera/data/kc_house_data_NaN.csv). It explores relationships between property features and sale price and compares regression models. The notebook downloads the CSV; no third-party dataset is redistributed here. Check the source provider's terms before reusing the data.

## Run

1. Install Python 3 and Jupyter.
2. Run `python3 -m pip install -r requirements.txt`.
3. Open `analysis.ipynb` and run cells in order. Internet access is needed for the source CSV.

The notebook contains selected code cells from the submitted work. Course-provided prompts and saved outputs have been omitted. I have not independently rerun this cleaned public copy in a fresh environment.

## Interpretation

The regression scores in this guided exercise describe fit on this dataset and setup. They do not establish causal effects of housing features or guarantee performance on other markets. In-sample scores should be read separately from held-out test scores.

**Student:** Nguyen Le Hong Anh (Cady) · CISC7204 Class B

## Paired project proposal: Washington State electric vehicles

The `Assignment/` folder in my local course materials contains a preliminary proposal and three figures for a paired project on electric-vehicle adoption in Washington State. My proposed role focused on geographic and manufacturer visualizations, dashboard design, data-quality checks, and proofreading. The figures are preliminary proposal material, not results from a completed analysis. They are included here to document my contribution; the original pair document and course files are not redistributed.

![Preliminary EV adoption trend](figures/ev_adoption_trend.png)

![Preliminary county share](figures/county_share.png)

![Preliminary leading manufacturers](figures/top_makes.png)
