# Safety Stock Calculation

## Project Overview

The objective of this project is to calculate safety stock using historical inventory transactions to better understand demand patterns and inventory requirements.

Assignments 1 and 2 build upon each other to achieve this objective. Assignment 1 focuses on data cleaning, preparation, and aggregation, while Assignment 2 applies statistical analysis to calculate safety stock at different service levels.

The results can help management make informed decisions about inventory levels, reduce the risk of stockouts, and improve inventory planning.

## Data Sources

### meta_data.csv

The meta_data.csv file provides a brief explanation of the features found in the transaction_data.csv file.

### transaction_data.csv

Each row in the transaction_data.csv file represents an individual inventory transaction. The dataset contains 742,817 transactions and 9 features.

## Methodology

### Step 1: Data Preparation and Formatting

Import the historical inventory transaction data and examine the dataset to understand its structure, features, and data types.

### Step 2: Standardize Column Names

Standardize column names to improve consistency and make the dataset easier to work with throughout the analysis.

### Step 3: Inspect and Clean Numerical Data

Identify potential outliers, incorrect negative values, and duplicate records. Duplicate records were retained because inventory managers may place multiple orders on the same day to meet demand.

### Step 4: Handle Missing Values

Identify missing values and determine how to handle them. Missing categorical values were replaced with "Unknown" to avoid unnecessarily removing transactions from the dataset.

### Step 5: Extract Geographic Information

Extract and organize geographic information to better understand the locations associated with inventory transactions and manufacturing operations.

### Step 6: Identify and Explore Eligible Inventory

Filter the dataset to identify make-to-stock finished goods transactions. Apply data aggregation, calculate sales values, and identify transactions with the highest and lowest order quantities and sales values.

The cleaned and filtered dataset provides the foundation for the safety stock calculations in the following steps.

### Step 7: Calculate SKU-Level Statistics

Exclude transactions with unknown SKU numbers and calculate descriptive statistics for each known SKU, including:

- Minimum
- Maximum
- Mean
- Median
- Variance
- Standard deviation
- Average lead time

These statistics help identify demand patterns and variability for individual products.

### Step 8: Calculate Safety Stock

Calculate safety stock for each SKU at three different service levels:

- 75% service level
- 90% service level
- 95% service level

Different service levels allow management to evaluate inventory requirements based on the desired level of protection against stockouts.

### Step 9: Evaluate Safety Stock Distribution

Identify the minimum, maximum, and average safety stock requirements at the 95% service level to understand how inventory requirements vary across SKUs.

### Step 10: Additional Safety Stock Analysis

Explore safety stock requirements using an empirical approach based on historical demand data. This provides an additional perspective on inventory requirements and demand variability.

## Key Findings

| Metric                                    |       Result |
| ----------------------------------------- | -----------: |
| Total inventory transactions              |      742,817 |
| Make-to-stock finished goods transactions |      295,343 |
| Known SKUs                                |          400 |
| Manufacturing sites                       |           18 |
| Divisions                                 |           54 |
| SKUs with calculated safety stock         |          400 |
| Average safety stock at 95% service level | 121.72 units |
| Minimum safety stock at 95% service level |  45.51 units |
| Maximum safety stock at 95% service level | 366.91 units |

## Tools and Technologies

- Python
- Pandas
- NumPy
- SciPy
- Jupyter Notebook
- Visual Studio Code

## How to Run the Source Code

1. Download or clone the repository.
2. Open the repository in Visual Studio Code.
3. Install the required Python libraries.
4. Open the combined Jupyter notebook in the notebook folder.
5. Run all notebook cells in order.

## Conclusion

This project demonstrates how historical inventory transactions can be transformed into meaningful information for inventory management through data cleaning, aggregation, and statistical analysis.

By calculating safety stock at different service levels, management can better understand inventory requirements and make informed decisions that balance product availability and inventory costs.
