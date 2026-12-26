# Customer Segmentation for a Marketing Campaign

English | [Português](README.pt-BR.md)

Academic data analysis and unsupervised learning project that explores and groups the customers of a marketing campaign.

## Problem

Marketing campaigns reach people with different profiles, buying habits and levels of engagement. Treating every customer the same way can make campaigns less effective and relevant offers harder to define. This project explores customer data to help identify groups with similar characteristics.

## Dataset

Adapted from a marketing campaign dataset for unsupervised learning: **2,212 customers** and **23 variables**.

| Group | Example variables |
|---|---|
| Demographics | Education, age, living situation |
| Finance | Income, total spending and spending by category |
| Family | Children and teenagers at home, family size, parent indicator |
| Buying behaviour | Web, catalogue, store and discount purchases |
| Digital engagement | Monthly website visits |
| Relationship | Time as a customer and recency of purchase |

Columns: `Education`, `Income`, `Kidhome`, `Teenhome`, `Recency`, `MntWines`, `MntFruits`, `MntMeatProducts`, `MntFishProducts`, `MntSweetProducts`, `MntGoldProds`, `NumDealsPurchases`, `NumWebPurchases`, `NumCatalogPurchases`, `NumStorePurchases`, `NumWebVisitsMonth`, `Customer_For`, `Age`, `Spent`, `Living_With`, `Children`, `Family_Size`, `Is_Parent`.

The notebook renames these columns to Portuguese.

## Method

1. Exploratory analysis with Pandas, Matplotlib and Seaborn.
2. Missing income values, if any, filled with the mean.
3. Thirteen numeric variables (income, spending, purchases and visits) scaled with `StandardScaler`.
4. K-Means, with the elbow method and silhouette score used to compare 2 to 10 clusters.

## Results

The notebook output groups customers into three clusters:

| Cluster | Customers | Mean income | Mean total spending | Mean website visits per month |
|---|---:|---:|---:|---:|
| 0 | 568 | 76,296 | 1,404 | 2.9 |
| 1 | 1,049 | 35,112 | 100 | 6.4 |
| 2 | 595 | 58,428 | 741 | 5.7 |

Customers with higher income spend much more and visit the website less. Those with the lowest income visit it most and spend least.

The silhouette score was 0.41 for two clusters and 0.33 for three, so three clusters give more detail but less clear separation.

## Technologies

- Python, Jupyter Notebook / Google Colab
- Pandas and NumPy
- Matplotlib and Seaborn
- scikit-learn

## Repository structure

```text
.
├── README.md
├── README.pt-BR.md
├── segmentacao-clientes-campanha-marketing.ipynb.ipynb
├── marketing_campaign2.csv
├── requirements.txt
└── .gitignore
```

## Running locally

You need Python 3.10 or newer and Git.

```bash
git clone https://github.com/diegovitor90/segmentacao-clientes-marketing.git
cd segmentacao-clientes-marketing
python -m venv venv
```

Activate the environment with `venv\Scripts\activate` on Windows or `source venv/bin/activate` on Linux and macOS. Then:

```bash
pip install -r requirements.txt
jupyter notebook
```

Open `segmentacao-clientes-campanha-marketing.ipynb.ipynb`.

## Current limitations

Before using similar results in real campaigns, it would be necessary to:

- Confirm the origin, quality and age of the data
- Document how missing values, duplicates and outliers are handled
- Ensure privacy and data protection compliance
- Check that the groups are stable and useful
- Define business metrics to evaluate the segments
- Test campaigns with control groups
- Monitor results, bias and changes in behaviour over time

## Next improvements

- Add a detailed data dictionary
- Add charts to this README
- Compare K-Means with other clustering methods
- Write a descriptive profile for each segment
- Build a dashboard to explore the segments

## Author

**Diego Vitor Lopes Gonçalves Souza**

- Software Engineering student, UNDB
- Specialisation in Artificial Intelligence, UNDB
- GitHub: [diegovitor90](https://github.com/diegovitor90)
