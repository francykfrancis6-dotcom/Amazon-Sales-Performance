# Amazon-Sales-Performance
This Power BI project analyzes Amazon sales and order activity through interactive dashboards. It presents sales trends, order counts, units sold, and average order value, with views by product category, size, location, order status, courier status and fulfillment method. The report help users explore sales patterns and monitor delivery performance

Mini Project: Amazon Sales Analysis with Excel and Power BI

Introduction 

 E-commerce has become an important part of the modern retail industry, generating large volumes of transactional data every day. Analyzing this data helps businesses understand sales performance, product demand, customer purchasing patterns, and operational efficiency. 
This project, Amazon Sales Performance & Business Intelligence Analysis, focuses on analyzing Amazon sales transaction data using Microsoft Power BI. The main objective is to transform raw sales data into meaningful business insights through data cleaning, exploratory data analysis, interactive visualizations, and dashboard development. 
The project examines different aspects of sales performance, including revenue trends, product category performance, geographical sales distribution, order status, cancellations, fulfilment methods, shipping services, and B2B versus B2C sales. 
Power BI is used to develop interactive dashboards that allow users to explore sales information through charts,  filters, and comparative analysis. 
The ultimate goal is to identify important business patterns, highlight operational challenges, and provide data-driven recommendations that can support better business decision-making.

Objective: Clean and analyse Amazon sales data, then present key findings in an interactive Power BI dashboard.

Tools: Microsoft Excel for initial review and PivotTables; Power BI Desktop for data preparation, visuals, and dashboard pages.

Project steps

1.	Prepare the data: Check headers, data types, blanks, inconsistent labels, and duplicate rows. Keep repeated order IDs if they represent different items in an order.
2.	Analyse in Excel: Create PivotTables to compare sales and units by month, category, size, state, status, and fulfilment method.
3.	Build the Power BI report: Import and clean the data in Power Query. Use distinct order counts where one order may have multiple item rows.
4.	Create dashboard pages:
o	Sales Overview: sales amount, units sold, distinct orders, monthly trend, category sales
o	Product Performance: sales by category, units by size, top products
o	Geography: sales by state or city
o	Order & Fulfilment: orders by status, fulfilment method, and courier status
5.	Add interactivity: Use date, category, status, and fulfilment slicers. Add page navigation so viewers can move between report pages.
6.	Present findings: Write evidence-based insights and recommendations using actual chart results.
   
Expected outcome
A cleaned dataset, Excel PivotTables, and a multi-page Power BI report that helps explore sales trends, product demand, geographic distribution, and fulfilment patterns.

Important: Define which order statuses count as completed sales before reporting sales totals. The Amount field alone does not show profit because the dataset does not include costs.

Preprocessing steps in Power BI

1.	Import the workbook: In Power BI Desktop, choose Home → Get data → Excel, select the Amazon sales workbook, choose its data sheet, then select Transform Data.
2.	Check the headers and rows: In Power Query, select Use First Row as Headers if needed. Remove completely blank rows and columns. Make sure each column has one clear header.
3.	Set the data types: Select each column and choose a type from Transform → Data Type:
o	Date → Date
o	Qty → Whole Number
o	Amount → Decimal Number or Fixed Decimal Number
o	Order ID, SKU, postal code, and category/status fields → Text
4.	Clean text: Select text columns such as Category, Status, and Fulfilment, then choose Transform → Format → Trim and Clean. Standardize labels that mean the same thing.
5.	Review missing or unusual values: Filter for blanks in Date, Order ID, Qty, and Amount. Check negative amounts, zero quantities, and invalid dates. Don’t remove these automatically; first determine whether they represent cancellations, returns, or errors.
6.	Check duplicates carefully: Don’t remove repeated Order ID values automatically—one order may have several product rows. Remove duplicates only when the full row is genuinely duplicated.
7.	Keep status information: Review the values in Status and decide which represent completed orders before calculating sales. Keep cancelled and pending records available for separate analysis.
8.	Apply the cleanup: Select Home → Close & Apply. In Report view, check that dates sort correctly and Amount and Qty summarize as expected.

Preprocessing the Amazon sales data in Excel

1.	Keep an untouched copy of the original workbook. Do the cleanup in a separate copy.
2.	Remove empty rows and columns from the data sheet. Make sure the first row contains one header per column, with no merged cells or title rows above it.
3.	Turn the data into a Table: click inside the data and press Ctrl+T. Check My table has headers, then select OK. This helps Excel include all rows in filters and PivotTables.
4.	Set the column formats:
o	Date → Date
o	Qty → Number, with 0 decimal places
o	Amount → Number or Currency
o	Order ID, SKU, and postal code → Text
5.	Clean text labels: select fields such as Status, Category, and Fulfilment, then use Data → Trim if available through Power Query, or remove extra spaces with a helper formula such as =TRIM(A2). Standardize labels that mean the same thing, then copy the cleaned results and use Paste Special → Values.
6.	Review blanks and unusual values: filter important columns such as Date, Order ID, Qty, and Amount for blanks. Check zero quantities, negative amounts, and invalid dates before deciding what they mean. Don’t delete them automatically; they may represent cancellations, returns, or data issues.
7.	Check duplicates carefully: repeated Order ID values may be valid because one order can contain multiple items. Use Data → Remove Duplicates only if you’ve confirmed the entire row is duplicated.
8.	Review order statuses: filter the Status column and note which values represent completed, cancelled, or pending orders. Keep the status column so you can analyze them separately.
9.	Save the cleaned copy as .xlsx before importing it into Power BI.




Insights to look for

•	Monthly sales trend: Which months have the highest and lowest sales? Do sales rise or fall over time?
•	Category performance: Which categories contribute the most sales? Compare sales with units sold to see whether high sales come from more items or higher-value items.
•	Product and size demand: Which sizes and styles sell most often? Are there products with low sales but high order volume?
•	Geographic concentration: Which states contribute the most sales or units? Are sales concentrated in a few locations?
•	Order and fulfilment patterns: What share of orders is cancelled or pending? Do fulfilment methods differ in order volume or courier status?

Recommendations to include in your project

•	Prioritize popular categories and sizes when planning inventory.
•	Review low-performing products before increasing stock or promotion for them.
•	Compare sales trends across months before recommending seasonal campaigns.
•	Investigate states with low sales alongside product availability and delivery status before proposing expansion.
•	Review cancellation and courier-status patterns to identify possible fulfilment issues.

Project limitations 

Include these limitations: 

1. The dataset covers approximately three months only. 
2. Customer IDs are unavailable, preventing customer retention analysis. 
3. Product cost information is unavailable, preventing profit calculation. 
4. Delivery and dispatch dates are unavailable, preventing delivery-time analysis. 
5. Inventory data is unavailable, preventing stock-level analysis. 
6. Cancellation reasons are unavailable, limiting root-cause analysis. 
7. The amount field includes records with different order statuses and should not automatically be treated as realized revenue.

Conclusion 

The Amazon Sales Performance and Business Intelligence Analysis project demonstrates how raw e-commerce transaction data can be transformed into meaningful business insights using Microsoft Power BI. 
Through data cleaning, preprocessing, exploratory data analysis, DAX calculations, and interactive dashboard development, the project examines important business dimensions, including sales performance, product categories, geographical distribution, order status, fulfilment methods, shipping services, and B2B versus B2C transactions. 
The analysis provides a structured understanding of sales patterns and operational activities during the available reporting period. The interactive dashboards make it easier to monitor key performance indicators, compare business segments, identify areas requiring attention, and support data-driven decision-making. 
Although the dataset has limitations regarding customer identification, product costs, inventory, and delivery timelines, it provides valuable opportunities for analyzing recorded sales and order operations. 
Overall, this project demonstrates the practical application of data analytics and business intelligence tools in transforming transactional data into actionable business information

