# Power-BI-Assignment-1-Data-Transformation-Data-Modeling
Imported “List of Orders.csv” into Power BI.
Clicked Transform Data on the preview window to open the Power Query Editor.
Selected the List of Orders query, navigated to Home > Keep Rows > Keep Top Rows, and entered 500 to restrict the dataset to the first 500 records. 
Ensured the “Order Date” column in the “List of Orders” table is set to data type 'Date'.
Changed the data type of “Amount” and “Target” columns to ‘Fixed Decimal Number’.
Formated the "CustomerName" column into proper case, ensuring consistent capitalization for each word.
Merged the "State" and "City" columns to create a new column named "Location" in the format ‘City, State’.
Created a new custom column named "Profit Margin" as the percentage of "Profit" divided by "Amount".
Added a new conditional column named "Profit Status" based on the values in the "Profit" column. condition applied: if the profit is less than 0, the label should be "Loss"; if the profit equals 0, the label should be "Break-Even"; and if the profit is greater than 0, the label should be "Profit".
Merged the "List of Orders" and "Order Details" tables into a new single table named "Orders Data" based on the "Order ID" relationship.
Checked for duplicate rows and missing values.
Applied sorting and filtering techniques on tables
Sorted the orders by Order Date in descending order to analyze recent trends.
filtered the orders to focus only on a specific state 'Tamil Nadu' for regional analysis.
Duplicated the “Order Details” table and calculate the count of each Order ID, average profit by Category.
Duplicated the “Sales Target” table and aggregate the total target amount by Month of Order Date.
Established a relationship between the “List of Orders” and “Order Details” tables using the ‘Order ID’ column.
 Built a relationship between the “Order Details” and “Sales Target” tables based on the ‘Category’ column. Ensured this relationship is active.
