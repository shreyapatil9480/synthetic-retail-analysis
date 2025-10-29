# Synthetic Retail Data Analysis

This repository contains a **self‑contained data analytics project** designed for aspiring **Business Analysts, Program Managers and Data Analysts**. The project uses a synthetic dataset that simulates orders placed on a fictional e‑commerce platform and demonstrates how to perform exploratory data analysis and build predictive models using Python.

## Project Overview

- "**Synthetic dataset (synthetic_sales_data.csv)**:" A CSV file with 1,000 rows representing customer transactions. Each row includes demographic information (age, gender, region), order details (date, product category, quantity, unit price), and behavioral features (loyalty status, promo usage, repeat purchase). The data is fully synthetic and safe for public use.purchase). The data is fully synthetic and safe for public use.
- **Exploratory analysis notebook (`analysis.ipynb`):** A Jupyter notebook that walks through data loading, summary statistics, visualization of key patterns, and correlation analysis.
- **Predictive models:** The notebook demonstrates:
  - A **Linear Regression** model to estimate total sales based on customer and order attributes.
  - A **Logistic Regression** model to predict whether a customer will make a repeat purchase.
- **Requirements file (`requirements.txt`):** Lists the Python dependencies required to run the analysis.

## Dataset Details

The dataset includes the following columns:

| Column               | Description                                                                      |
|----------------------|----------------------------------------------------------------------------------|
| OrderID              | Unique identifier for each transaction                                           |
| OrderDate            | Date of the order (between Jan 1 2023 and Dec 31 2024)                           |
| CustomerID           | Anonymized customer identifier                                                   |
| Gender               | `Male` or `Female`                                                               |
| Age                  | Customer age in years (18 – 69)                                                  |
| Region               | Geographic region (`North`, `South`, `East`, `West`)                             |
| ProductCategory      | Category of the purchased product (`Electronics`, `Clothing`, `Home`, etc.)      |
| Quantity             | Number of units purchased                                                        |
| UnitPrice            | Price per unit in USD                                                            |
| Sales                | Total sales amount (`Quantity × UnitPrice`)                                      |
| PaymentMethod        | Payment method (`Credit Card`, `Debit Card`, `PayPal`, `Cash`)                   |
| DeliveryTime         | Delivery time in days                                                            |
| IsReturned           | Whether the order was returned (`0` = no, `1` = yes)                            |
| CustomerSatisfaction | Customer satisfaction rating (1 – 5)                                             |
| PurchaseTime         | Time of day (`Morning`, `Afternoon`, `Evening`, `Night`)                         |
| PromoUsed            | Whether a promotional code was used (`0` = no, `1` = yes)                       |
| CustomerTenure       | Customer tenure in months                                                        |
| CustomerIncome       | Customer annual income in thousands of USD                                       |
| LoyaltyMember        | Whether the customer is a loyalty program member (`0` = no, `1` = yes)           |
| RepeatPurchase       | Target variable indicating repeat purchases (`0` = no, `1` = yes)               |

## Getting Started

To run the notebook locally, follow these steps:

1. **Clone the repository**

   ```bash
   git clone https://github.com/<your‑username>/synthetic‑retail‑analysis.git
   cd synthetic‑retail‑analysis
   ```

2. **Create a virtual environment (optional but recommended)**

   ```bash
   python -m venv .venv
   source .venv/bin/activate  # On Windows use `.venv\Scripts\activate`
   ```

3. **Install dependencies**

   ```bash
   pip install -r requirements.txt
   ```

4. **Launch Jupyter Notebook**

   ```bash
   jupyter notebook
   ```

5. **Open and run the notebook**

   In the Jupyter dashboard, open **`analysis.ipynb`**, run the cells sequentially, and explore the results.

## Usage and Customization

- Feel free to modify the synthetic dataset, adjust the model parameters, or extend the analysis. The dataset generation code can be adapted for different sizes or structures to match various business scenarios.
- The notebook is written to be beginner‑friendly while still showcasing best practices in data analysis and modeling.

## Contributing

Pull requests are welcome. For major changes, please open an issue first to discuss what you would like to change.

## License

This project is released under the MIT License. See the [LICENSE](LICENSE) file for details.

