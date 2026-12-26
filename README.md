# Google Play Store App Analytics

Exploratory analysis of Google Play Store app data to understand ratings, review activity, installs and category-level patterns.

## Business questions
- Which categories show strong engagement?
- How do free and paid apps compare?
- What relationships exist between ratings, reviews, installs and app characteristics?

## Workflow
Inspect data types and distributions; prepare app-level data; compare groups; visualize trends; interpret findings for product and market analysis.

## Tools
Python, Pandas, NumPy, Matplotlib and Seaborn.

## Files
- [Analysis notebook](PlayStore_App_Review_EDA.ipynb)
- [Python dependencies](requirements.txt)

## Reproduce the analysis
Obtain the original permitted Play Store dataset and the prepared CSV referenced by the notebook, or reproduce the preparation from the available data. Open in Google Colab or install dependencies with `python -m pip install -r requirements.txt`. Update Google Drive and local CSV paths before executing. The CSVs are not bundled.

## Limitations
App ratings and installs are observational; relationships do not establish causality. Store listings may change over time.

## Contributions
Team project. Mukesh Regar and the original contributors are credited in the notebook.
