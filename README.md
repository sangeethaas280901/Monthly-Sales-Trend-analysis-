# Monthly-Sales-Trend-analysis-
Analyzed monthly sales trends using Python by converting order dates to datetime, extracting months ,grouping sales data, and visualizing total monthly using Pandas and Matplotlib.
#Tools & Libraries
-Python
-Pandas
-Numpy
-Matplotlib
-Seaborn
#Dataset Columns Used
-Order Date
-Sales
-Customer Details
-Ship Mode
-Segment
-Region/State
#Project Steps
-Loaded dataset using Pandas
-Checked dataset strucure using df.info()
-Converted Order date to datetime format
-Extracted Month from Order Date
-Grouped data by Month
-Calculated total monthly sales
-Created line plot for monthly sales trend
#Code Logic
-Convert date column using pd.to_datetime()
-Create new Month column using .dt.month
-Apply groupby() on Month
-Calculate total sales using sum()
-Plot line chart using matplotlib
#Visualization
Line chart showing monthly sales trend from Month 1 to Month 12
#Key Insights
-Sales fluctuate across different months
-Some months show peak sales performance
-Certain months have lower sales
-Useful for identifying seasonal sales trends
#Conclusion
This project demonstrates time bsaed analysis using pandas datetime functions and visualization of monthly sales trends.
#Author
Sangeetha
