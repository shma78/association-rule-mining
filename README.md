# Association Rule Mining and Data Mining Workflows

Market-basket transaction preprocessing and Orange workflows for association analysis and classifier comparison.

**Author:** Shideh Maleki · Graduate Data Mining coursework

## What I worked on

- Converted market-basket records into transaction/item format using pandas.
- Used Orange Frequent Itemsets and Association Rules widgets.
- Built an additional Orange workflow for imputation, preprocessing and comparison of kNN, SVM, Random Forest and AdaBoost.

## Getting started

Install `requirements.txt` for Python preprocessing. Provide your authorized market-basket CSV as `data/Market Basket.csv` and run `market_basket_preprocessing.ipynb` to generate transaction2.csv. Open `association_rules.ows` in Orange3 with the Associate add-on, and select the generated CSV in the File widget. The separate `classification_comparison.ows` uses an Adult dataset; choose your own authorized copy in its File widget.

## Notes

The original transaction CSV and coursework reports are not redistributed. Local file-history settings have been removed from Orange File widgets, so input files must be selected manually. The Python notebook handles preprocessing; association discovery and classifier comparison are visual Orange workflows.

This repository documents coursework and hands-on experiments, not a peer-reviewed result or a claim of a novel method.
