# Elevate-Lab-Task7
SQLite Database using Python


Sales Data Analysis 

This project demonstrates how to build a complete data-analysis pipeline using SQLite, SQL, pandas, and Matplotlib.

Each step below explains what your code accomplished and why it was necessary.

1. Creating the SQLite Database:
   
A.Importing the SQLite module:

You began by importing the sqlite3 module, which allows Python to communicate with SQLite databases.

B.Creating a database connection:

You created a connection to a database file named sales.db.
If the file did not exist, SQLite automatically created it.

 C.Creating a cursor

You created a cursor object.
A cursor is used to execute SQL commands inside the database.

 2. Creating the Sales Table:

You created a table named sales_data using SQL.

Fields included:

id — a unique identifier for each record

date — the date of the sale

product — the product name

quantity — the number of units sold

price — the price per unit

You used CREATE TABLE IF NOT EXISTS to ensure the table is created only if it doesn’t already exist.
Finally, you committed the changes to save the table.

 3. Inserting Sample Data:

You prepared a list of sample sales entries, where each entry contained:

a sale date

a product name

a quantity

a price

You inserted all entries into the table using executemany(), which efficiently inserts multiple rows at once.
Then you committed the changes to the database to store the data permanently.

 4. Running SQL Queries and Loading Results with Pandas:

After inserting data, you used pandas (pd.read_sql) to run SQL queries and load the results into DataFrames for analysis.


 A. Total Quantity Sold per Product:

You wrote an SQL query that:

Groups all rows by product

Calculates the total quantity sold for each product

This allows you to compare the popularity of each product based on total units sold.

 B. Average Price Per Product:

You wrote an SQL query that:

Groups data by product

Calculates the average price for each product

This helps identify pricing patterns and compare products' typical selling prices.

 C. Filtering Products Based on Quantity:

You wrote a query that:

Groups products by name

Filters out any products with low total sales

Shows only products that exceed a certain total quantity

This helps you exclude low-volume items and focus on key performers.

 D. Calculating Total Revenue Per Product:

You created a query that:

Multiplies quantity × price for each sale

Sums the calculated values for each product

Returns total units sold and total revenue

This provides insight into which products generate the highest earnings.

5. Creating Visualizations with Matplotlib:

After analyzing your data, you used Matplotlib to create charts for better visual understanding.

 A. Bar Chart — Revenue per Product:

You created a bar chart where:

The x-axis lists products

The y-axis represents revenue

This visualization makes it easy to compare earnings across products.

You saved the chart as bar_chart.png.

 B. Pie Chart — Product Share by Quantity:

You created a pie chart where each slice represents a product's share of total units sold.

You saved the pie chart as pie_chart.png.

 C. Scatter Plot — Product vs Quantity:

You created a scatter plot showing the relationship between each product and how many units of that product were sold.

You saved the scatter plot as scatter_chart.png.

 6. Closing the Database Connection:

At the end of your workflow, you closed the database connection using:

conn.close()


