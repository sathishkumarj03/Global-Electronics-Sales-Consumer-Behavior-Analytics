# 🌍 Global Electronics – Power BI Dashboard

## 📌 Dashboard Overview
This project analyzes **Global Electronics** retail sales data using **Power BI** to generate insights on revenue, customers, products, categories, and performance across multiple regions and demographics.  

---

## 📈 Key Performance Indicators (KPIs)

- **Total Sales:** $55.76M  
```dax
Total Sales = SUM('Orders'[Sales])
```

- **Total Products:** 2,517  
```dax
Total Products = DISTINCTCOUNT('Products'[ProductID])
```

- **Average Order Value (AOV):** $2.12K  
```dax
Average Order Value = DIVIDE([Total Sales], [Total Orders], 0)
```

- **Total Customers:** 12K  
```dax
Total Customers = DISTINCTCOUNT('Customers'[CustomerID])
```

- **Total Stores:** 67  
```dax
Total Stores = DISTINCTCOUNT('Stores'[StoreID])
```

- **Total Orders:** 26K  
```dax
Total Orders = COUNTROWS('Orders')
```

- **Repeat Customer Rate:** 0.87  
```dax
Repeat Customer Rate =
DIVIDE(
    CALCULATE(
        DISTINCTCOUNT('Orders'[CustomerID]),
        FILTER('Orders', 'Orders'[Order Count] > 1)
    ),
    DISTINCTCOUNT('Orders'[CustomerID])
)
```

---

## 📊 Charts & Explanations

### Row 1
**1. Total Sales, Product Count, Total Products, Total Quantity, and Total Customers by Year (Line Chart)**  
- **X-axis:** Year  
- **Y-axis:** Sales, Products, Quantity, Customers  
```dax
Total Quantity = SUM('Orders'[Quantity])  
Year = YEAR('Orders'[OrderDate])
```
**Explanation:** Shows sales growth trend and how product availability and customers increased over years.  

**2. Total Sales, First Category, and First Brand by Product Name (Bar Chart)**  
- **X-axis:** Product Name  
- **Y-axis:** Sales  
```dax
First Category =
CALCULATE(
    FIRSTNONBLANK('GLOBAL_ELECTRONICS'[Category], 1),
    ALLEXCEPT('GLOBAL_ELECTRONICS', 'GLOBAL_ELECTRONICS'[Product_Name])
)
First Brand =
CALCULATE(
    FIRSTNONBLANK('GLOBAL_ELECTRONICS'[Brand], 1),
    ALLEXCEPT('GLOBAL_ELECTRONICS', 'GLOBAL_ELECTRONICS'[Product_Name])
)
```
**Explanation:** Identifies top-performing products with their first-level brand and category split.  

**3. Total Sales, Total Orders, and Total Customers by Category and Sub-Category (Stacked Column)**  
- **X-axis:** Category → Sub-Category  
- **Y-axis:** Sales, Orders, Customers  
```dax
Sales by Category =
CALCULATE([Total Sales], ALLEXCEPT('GLOBAL_ELECTRONICS','GLOBAL_ELECTRONICS'[Category]))
SubCategory = RELATED('Products'[SubCategory])
```
**Explanation:** Highlights which categories/subcategories generate higher orders, sales, and attract more customers.  

---

### Row 2
**4. Count of Product Name by Category and Brand (Stacked Bar)**  
- **X-axis:** Category  
- **Y-axis:** Product Count  
- **Legend:** Brand  
```dax
Product Name Count = DISTINCTCOUNT('GLOBAL_ELECTRONICS'[Product_Name])
```
**Explanation:** Shows how product variety is distributed across brands within each category.  

**5. Profit, Total Orders, and Total Sales by State (Column Chart)**  
- **X-axis:** State  
- **Y-axis:** Sales, Orders, Profit  
```dax
Total Profit = SUM('Orders'[Profit])
```
**Explanation:** Reveals regional performance with top states contributing more revenue and profitability.  

**6. Count of CustomerKey and Total Sales by Age Category (Column Chart)**  
- **X-axis:** Age Group  
- **Y-axis:** Customer Count & Sales  
```dax
Age Bin =
SWITCH(
    TRUE(),
    Customers[Age] <= 25, "18-25",
    Customers[Age] <= 35, "26-35",
    Customers[Age] <= 45, "36-45",
    "46+"
)
```
**Explanation:** Highlights customer distribution by age and spending patterns, showing key demographics.  

---

### Row 3
**7. Total Sales and Total Customers by Gender (Pie Chart)**  
- **Legend:** Gender  
- **Values:** Sales, Customers  
```dax
Sales by Gender =
CALCULATE([Total Sales], ALLEXCEPT('GLOBAL_ELECTRONICS','GLOBAL_ELECTRONICS'[Gender]))
Customers by Gender =
CALCULATE([Total Customers], ALLEXCEPT('GLOBAL_ELECTRONICS','GLOBAL_ELECTRONICS'[Gender]))
```
**Explanation:** Gender split of customers and their contribution to sales.  

**8. Total Orders by Order Day (Column Chart)**  
- **X-axis:** Day of Week  
- **Y-axis:** Order Count  
```dax
Order Day = FORMAT('Orders'[OrderDate], "dddd")
```
**Explanation:** Identifies busiest order days, useful for staffing and logistics planning.  

**9. Total Sales, Sales Target, Total Customers, and Profit by Year (Clustered Column)**  
- **X-axis:** Year  
- **Y-axis:** Sales, Profit, Customers  
```dax
Sales Target = [Total Sales] * 1.1
```
**Explanation:** Compares actual performance with targets and profit margins annually.  

---

### Row 4
**10. Count of Exchange by Year and Currency (Pie/Donut)**  
- **Legend:** Currency  
- **Values:** Count of Exchange  
```dax
Exchange Count = COUNT('Orders'[Currency])
```
**Explanation:** Shows how international sales transactions vary by year and currency type.  

**11. Total Sales, Profit, and Total Quantity by Brand (Bar Chart)**  
- **X-axis:** Brand  
- **Y-axis:** Sales, Profit, Quantity  
```dax
Sales by Brand = SUM('Orders'[Sales])  
Quantity by Brand = SUM('Orders'[Quantity])  
Profit by Brand = SUM('Orders'[Profit])
```
**Explanation:** Highlights brand-level performance by revenue and profitability.  

**12. Count of CustomerKey by Continent (Donut Chart)**  
- **Legend:** Continent  
- **Values:** Customer Count  
```dax
Continent = RELATED('Geography'[Continent])
```
**Explanation:** Displays customer distribution globally, showing dominance in North America and Europe.  

---

## 📥 Dashboard PDF
[📄 View Dashboard PDF](https://github.com/sathishkumarj03/Global-Electronics-Sales-Consumer-Behavior-Analytics/blob/main/global%20electronics%20sales%20and%20consumer%20behaviour%20analytics.pdf)

---

## 👨‍💻 Created by
**Sathish** – Power BI & SQL Developer
