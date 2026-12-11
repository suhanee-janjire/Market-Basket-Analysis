Market Basket Analysis Using Python

1. Project Overview

Market Basket Analysis is a data analysis project developed using Python. It identifies products that customers frequently purchase together using association rule mining.

This project helps supermarkets understand customer purchasing behaviour and improve product recommendations.

2. Problem Statement

To analyse supermarket transaction data and identify frequently purchased product combinations using the Apriori algorithm. The analysis helps businesses improve product placement, create combo offers, and increase sales.

3. Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Mlxtend
- Jupyter Notebook

4. Dataset Information

The project uses supermarket transaction data.

Dataset columns:

- Transaction_ID
- Product

The sample dataset contains 15 transactions and 38 product records.

Products included:

- Bread
- Butter
- Milk
- Eggs

5. Project Features

1. Load supermarket transaction data.
2. Perform data cleaning and preprocessing.
3. Analyse product purchase frequency.
4. Identify frequently purchased products.
5. Create transaction-product matrices.
6. Apply the Apriori algorithm.
7. Generate association rules.
8. Visualise product relationships.
9. Generate product recommendations.
10. Identify useful business insights.

6. Key Concepts

Market Basket Analysis: Identifies products frequently purchased together.

Apriori Algorithm: Finds frequent itemsets in transaction data.

Support: Measures how frequently an itemset appears in all transactions.

Confidence: Measures how often product B is purchased when product A is purchased.

Lift: Measures the strength of association between products.

7. Project Structure

Market_Basket_Analysis/
│
├── market-basket-data.csv
├── Market_Basket_Analysis.ipynb
├── cleaned_market_basket_data.csv
├── frequent_itemsets.csv
├── association_rules.csv
└── README.md

8. Installation

Install the required libraries:

pip install pandas numpy matplotlib seaborn mlxtend

9. How to Run the Project

1. Download or clone the repository.
2. Open the project folder.
3. Open Market_Basket_Analysis.ipynb using Jupyter Notebook.
4. Install the required libraries.
5. Run all notebook cells.
6. View the analysis results and visualisations.

10. Business Applications

- Product recommendation systems.
- Supermarket product placement.
- Combo offers and promotional strategies.
- Customer purchasing behaviour analysis.
- Sales improvement strategies.

11. Conclusion

Market Basket Analysis helps identify relationships between products purchased by customers. Using the Apriori algorithm and association rule mining, businesses can discover purchasing patterns and make better marketing decisions.

12. Author

Suhanee Arun Janjire

Electronics and Telecommunication Engineering

Skills: Python, SQL, Pandas, NumPy, Data Analysis