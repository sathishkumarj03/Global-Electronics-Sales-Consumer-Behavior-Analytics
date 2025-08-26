# 🌍 Global Electronics – Power BI Dashboard

## 📌 Dashboard Overview
This Power BI project explores **Global Electronics** sales, customer behavior, and product performance. The dashboard delivers insights into revenue growth, product categories, regional sales, demographic patterns, and repeat customer trends. It combines **MySQL data processing** with **Power BI visualization** to enable better decision-making.

---

## 📈 Key Performance Indicators (KPIs)

- **Total Sales:** $55.76M  
```dax
-- New Measure
Total Sales = SUM('Orders'[Sales])
Total Products: 2,517
-- New Measure
Total Products = DISTINCTCOUNT('Products'[ProductID])
Average Order Value (AOV): $2.12K
-- New Measure
Average Order Value = DIVIDE([Total Sales], [Total Orders], 0)
Total Customers: 12K
-- New Measure
Total Customers = DISTINCTCOUNT('Customers'[CustomerID])
Total Stores: 67
-- New Measure
Total Stores = DISTINCTCOUNT('Stores'[StoreID])
Total Orders: 26K
-- New Measure
Total Orders = COUNTROWS('Orders')
Repeat Customer Rate: 0.87
-- New Measure
Repeat Customer Rate =
DIVIDE(
    CALCULATE(
        DISTINCTCOUNT('Orders'[CustomerID]),
        FILTER('Orders', 'Orders'[Order Count] > 1)
    ),
    DISTINCTCOUNT('Orders'[CustomerID])
)
## 📊 Charts Explanation
### 1. Total Sales, Product Count, Total Products, Total Quantity, and Total Customers by Year (Line Chart)
X-axis: Year

Y-axis: Total Sales

Tooltip: Product Count, Total Products,Total Quantity,Total Customers
Explanation: Tracks business performance trends over time, showing growth patterns in sales, product portfolio, and customer base.

### 2. Total Sales, First Category, and First Brand by Product Name (Bar Chart)
X-axis: Total Sales

Y-axis: Product Name
-- New Measure
First Category = 
CALCULATE(
    FIRSTNONBLANK('GLOBAL_ELECTRONICS'[Category], 1),
    ALLEXCEPT('GLOBAL_ELECTRONICS', 'GLOBAL_ELECTRONICS'[Product_Name])
)

-- New Measure
First Brand = 
CALCULATE(
    FIRSTNONBLANK('GLOBAL_ELECTRONICS'[Brand], 1),
    ALLEXCEPT('GLOBAL_ELECTRONICS', 'GLOBAL_ELECTRONICS'[Product_Name])
)
Explanation: Identifies top-performing individual products and their associated categories and brands.

3. Total Sales, Total Orders and Total Customers by Category and Subcategory (Stacked Bar)
X-axis: Category

Y-axis: Total Sales / Orders / Customers

Legend: Sub-Category
-- New Measure
Sales by Category = 
CALCULATE(
    [Total Sales],
    ALLEXCEPT('GLOBAL_ELECTRONICS', 'GLOBAL_ELECTRONICS'[Category])
)
-- New Measure
SubCategory = RELATED('Products'[SubCategory])
Explanation: Analyzes product category performance distribution and customer engagement across subcategories.

4. Count of Product Name by Category and Brand (Bar – Horizontal)
Dataset: GLOBAL_ELECTRONICS

X-axis: Count of Product Name

Y-axis: Category

Legend: Brand
-- New Measure
Product Name Count = DISTINCTCOUNT('GLOBAL_ELECTRONICS'[Product_Name])
Explanation: Shows product portfolio diversity across categories and brand presence in each segment.
5. Profit, Total Orders, and Total Sales by State (Column Chart)

X-axis: Profit

Y-axis: State
-- New Measure
Total Profit = SUM('Orders'[Profit])
Explanation: Highlights sales and profitability by state.


6. Count of CustomerKey and Total Sales by Age Category (Column Chart)
X-axis: Age Category

Y-axis: Count of CustomerKey
-- New Measure
Age Bin =
SWITCH(
    TRUE(),
    Customers[Age] <= 25, "18-25",
    Customers[Age] <= 35, "26-35",
    Customers[Age] <= 45, "36-45",
    "46+"
)
Explanation: Shows customer demographics and sales contribution by age group.

7. Total Sales and Total Customers by Gender (Pie Chart)
Legend: Gender

Values: Total Sales
-- New Measure
Sales by Gender = 
CALCULATE(
    [Total Sales],
    ALLEXCEPT('GLOBAL_ELECTRONICS', 'GLOBAL_ELECTRONICS'[Gender])
)

-- New Measure
Customers by Gender = 
CALCULATE(
    [Total Customers],
    ALLEXCEPT('GLOBAL_ELECTRONICS', 'GLOBAL_ELECTRONICS'[Gender])
)
Explanation: Gender-based market segmentation analysis showing purchasing power distribution.

8. Total Orders by Order Day (Bar Chart)
X-axis: Order Day

Y-axis: Total Orders
-- Order Day = FORMAT('Orders'[OrderDate], "dddd")
Explanation: Reveals busiest weekdays for orders.

9. Total Sales, Sales Target, Total Customers, and Profit by Year (Clustered Column)
X-axis: Year
Y-axis: Total Sales
Explanation: Compares yearly sales to targets with profit and customer growth.

10. Count of Exchange by Year and Currency (Pie Chart)
Legend: Currency

Values: Count of Exchange
-- New Measure
Exchange Count = COUNT('Orders'[Currency])
Explanation: Shows transaction counts segmented by year and currency.


11. Total Sales, Profit, and Total Quantity by Brand (Bar Chart)

X-axis: Brand

Y-axis:  Total Sales
--Sales by Brand = SUM('Orders'[Sales])
--Quantity by Brand = SUM('Orders'[Quantity])
--Profit by Brand = SUM('Orders'[Profit])
Explanation: Brand performance comparison showing sales effectiveness, profitability, and volume metrics.

12. Count of CustomerKey by Continent (Donut Chart)
Legend: Continent

Values: Count of CustomerKey
Explanation: Global customer distribution analysis showing international market penetration and regional focus areas.





