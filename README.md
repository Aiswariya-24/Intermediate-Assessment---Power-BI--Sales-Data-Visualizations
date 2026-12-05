# Intermediate-Assessment---Power-BI--Sales-Data-Visualizations
In this assignment, I analyzed a 1,000-row sales dataset and performed data cleaning, DAX calculations, and interactive visualization in Power BI.       
What I did,           
1. Data Cleaning (Power Query Editor)
- Imported the dataset into Power Query Editor and checked for duplicate records, removing duplicates based on OrderID.
- Standardized OrderDate and all other columns to their appropriate data types.
Handled missing values across columns:
- Replaced missing Customer Names, Products and Region entries with "Unknown" to retain full order volume.
- Handled null values in OrderDate using Fill Down.
- Calculated missing Sales values by multiplying Unit Price and Quantity, and calculated missing Profit values by subtracting Cost from Sales via custom columns.
  
2. DAX Calculations 
- Created a Calculated Table named East Region Orders and filtered orders from the East region.
- Created a Calculated Column named Profit-Cost Difference by calculating the difference between the Profit and Cost columns.
- Create a Calculated Measure named Total Profit to find total profit earned and used Card to display it.          

3. Data Visualization
- Created a Pie Chart showing order distribution across different regions.
- Created a Column Chart to display the top 5 trending products based on the number of times each product was ordered.
- Created a Line Chart to show the profit trend over time.
  
**Insights**
- The highest orders are in Eastern region followed by South, West and North.
- Monitor leads the top 5 closely followed by Laptop, Bookshelf, Cabinet and Headphones.
- Yearly profit fluctuates noticeably, highest profit is showing in 1986 and lowest in 2025.
