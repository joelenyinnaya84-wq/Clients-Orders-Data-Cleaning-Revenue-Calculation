# Clients-Orders-Data-Cleaning-Revenue-Calculation
An End-to-End python(pandas & Matplotlib)project demonstrating how raw external order files(Clients_Orders.csv) are cleaned, standardized, enriched with calculated revenue columns, and exported into client-ready Excel and Visual deliverables

PROBLEM STATEMENT

Client order exports frequently suffer from duplicate records, missing order quantities, currency symbols stored as strings, and inconsistent date formats(YYYY-MM-DD, MM/DD/YYYY, YYYY/MM/DD), blocking accurate revenue reporting.

KEY STEPS PERFORMED
1. External File Ingestion: Loaded raw CSV order records using pd.read_csv()
2. Deduplication & Missing Values: Removed duplicate transaction rows and imputed missing Qty entries.
3. Currency & Date Standardization: Stripped $ symbols from Unit_Price and standardized mixed date formats using pd.to_datetime(..., format="mixed").
4. Revenue Calculation: Engineered a new Total_Revenue column (Qty * Unit_Price).
5. Reporting & Export: Summarized total revenue by item, generated a bar chart (Client_Revenue_Chart.png), and exported the final dataset (Cleaned_Client_Orders.xlsx).

TOOLS USED
1. Python 3
2. Pandas
3. Matplotlib
4. Jupyter Notebook

PROJECT FILES

1. Client_Orders_Data_Cleaning_and_Revenue_Calculation.ipynb - Complete Jupyter Notebook
2. Cleaned_Client_Orders.xlsx - Cleaned excel deliverable
3. Client_Revenue_Chart.png - Visual breakdown of total revenue by item
