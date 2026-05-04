# Monthly Sales Trend Analysis

##  Project Overview
This project analyzes monthly sales trends using Python by converting order dates into datetime format, extracting months, and visualizing total monthly sales.

##  Tools & Libraries Used
- Python  
- Pandas  
- NumPy  
- Matplotlib  
- Seaborn  

##  Dataset Columns
- Order Date  
- Sales  
- Customer Details  
- Ship Mode  
- Segment  
- Region/State  

##  Project Steps
1. Loaded dataset using Pandas  
2. Checked dataset structure using `df.info()`  
3. Converted Order Date to datetime format  
4. Extracted Month from Order Date  
5. Grouped data by Month  
6. Calculated total monthly sales  
7. Created line plot for monthly sales trend  

##  Code Logic
- Convert date column using:
  ```python
  pd.to_datetime()
## Visualization

Line chart showing monthly sales trends from Month 1 to Month 12.

## Key Insights
Sales fluctuate across different months
Some months show peak sales performance
Certain months have lower sales
Useful for identifying seasonal trends

## Conclusion

This project demonstrates time-based analysis using datetime functions and visualization of monthly sales trends.

## Author
Sangeetha
