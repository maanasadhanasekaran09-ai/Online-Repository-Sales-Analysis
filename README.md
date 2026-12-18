Online Retail Sales Analysis using Python
Project Overview:
This project focuses on analyzing an Online Retail Sales dataset using Python and Pandas.
The main objective is to clean the dataset, handle missing values, remove duplicate records, 
and perform sales analysis to identify useful business insights.

Technologies Used:
- Python
- Pandas
- NumPy
- Jupyter Notebook
- Excel Dataset
  
Dataset Information:
- Dataset Name: Online Retail II
- File Name: "online_retail_II.xlsx"
- Total Initial Records: 525,461
- Total Columns: 8
  
Dataset Columns:
1. Invoice
2. StockCode
3. Description
4. Quantity
5. InvoiceDate
6. Price
7. Customer ID
8. Country
   
Project Steps and Methods:
1. Import Libraries
Imported Pandas and NumPy libraries for data manipulation and analysis.
2. Load Dataset
Loaded the Excel dataset using "pd.read_excel()".
3. Data Exploration
- "df.head()" – Displayed the first five records.
- "df.shape" – Checked the number of rows and columns.
- "df.info()" – Checked column names, data types, and non-null values.
- "df.columns" – Displayed all column names.
4. Missing Value Analysis
- "df.isnull().sum()" – Identified missing values.
- "df.isnull().mean() * 100" – Calculated missing value percentages.
5. Data Cleaning
- Removed records with missing Customer ID using "dropna()".
- Removed duplicate records using "drop_duplicates()".
6. Feature Creation
Created a new column called "TotalAmount".
Formula:
"TotalAmount = Quantity * Price"
7. Statistical Analysis
Used "df.describe()" to calculate statistical summaries.
8. Sales Analysis
Performed the following analyses:
- Top 10 best-selling products based on quantity.
- Top 10 products based on total sales amount.
- Country-wise sales analysis.
- Customer-wise sales analysis.
- Monthly sales analysis.
- Total sales by country.
- Total quantity sold.
- Total sales amount.
- Total number of unique customers.
- Total number of unique invoices.
- Top 10 customers by purchase quantity.
- Average product price.
- Country-wise customer count.
- Highest sales transaction.
- Lowest sales transaction.
- Negative quantity records (returns).
9. Final Dataset Verification
Used "df.info()" and "df.shape" to verify the cleaned dataset.
10. Export Cleaned Dataset
Saved the cleaned dataset as an Excel file using "to_excel()".

Output file: "Cleaned_Online_Retail_Sales.xlsx"

Conclusion:
This project demonstrates how Python and Pandas can be used to clean and 
analyze retail sales data. It helps understand product performance, customer purchasing patterns, 
country-wise sales, and monthly sales trends.
