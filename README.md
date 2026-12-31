```python
import pandas as pd
import matplotlib.pyplot as plt

# Load Dataset
data = pd.read_csv("data/retail_sales.csv")

# Display Dataset
print("Retail Sales Dataset")
print(data.head())

# Total Sales
total_sales = data["Sales_INR"].sum()
print("\nTotal Sales:", total_sales)

# Category-wise Sales
category_sales = data.groupby("Category")["Sales_INR"].sum()
print("\nCategory Wise Sales:")
print(category_sales)

# City-wise Sales
city_sales = data.groupby("City")["Sales_INR"].sum()
print("\nCity Wise Sales:")
print(city_sales)

# Monthly Sales
data["Date"] = pd.to_datetime(data["Date"])
data["Month"] = data["Date"].dt.month

monthly_sales = data.groupby("Month")["Sales_INR"].sum()
print("\nMonthly Sales:")
print(monthly_sales)

# Category Sales Chart
category_sales.plot(kind="bar", title="Category Wise Sales")
plt.xlabel("Category")
plt.ylabel("Sales (INR)")
plt.tight_layout()
plt.show()

# Monthly Sales Chart
monthly_sales.plot(kind="line", marker="o", title="Monthly Sales Trend")
plt.xlabel("Month")
plt.ylabel("Sales (INR)")
plt.tight_layout()
plt.show()

print("\nData Analysis Completed Successfully!")
```
