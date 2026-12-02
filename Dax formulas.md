# DAX Formulas – E-commerce Sales Analytics

## 1. Total Sales
```dax
Total Sales = SUM(OrdersTable[Sales])
```

## 2. Total Profit
```dax
Total Profit = SUM(OrdersTable[Profit])
```

## 3. Total Orders
```dax
Total Orders = COUNTROWS(OrdersTable)
```

## 4. Unique Customers
```dax
Unique Customers = DISTINCTCOUNT(OrdersTable[Customer ID])
```

## 5. Average Order Value
```dax
Average Order Value = DIVIDE([Total Sales], [Total Orders], 0)
```

## 6. Profit Margin %
```dax
Profit Margin % = DIVIDE([Total Profit], [Total Sales], 0)
```

## 7. Returned Orders
```dax
Returned Orders =
CALCULATE(
    COUNTROWS(OrdersTable),
    OrdersTable[Order Status] = "Returned"
)
```

## 8. Cancelled Orders
```dax
Cancelled Orders =
CALCULATE(
    COUNTROWS(OrdersTable),
    OrdersTable[Order Status] = "Cancelled"
)
```