# MSSQL Interview Questions — Taiwan-Based Companies

> Companies: TSMC · MediaTek · Foxconn · ASUS · Acer · Quanta · Compal · Pegatron · Wistron
>            Delta Electronics · Largan Precision · HTC · Catcher Technology · Synnex
>
> Industry Focus: Semiconductor · EMS/ODM · Consumer Electronics · ERP/MES · Supply Chain · IoT
>
> Sources researched: DataLemur, InterviewQuery, Taro, Glassdoor, LeetCode, Blind, LinkedIn Jobs
> Last Updated: 2026-07-07

---

## TABLE OF CONTENTS

1. [TSMC](#1-tsmc)
2. [MediaTek](#2-mediatek)
3. [Foxconn (Hon Hai)](#3-foxconn-hon-hai)
4. [ASUS and Acer](#4-asus-and-acer)
5. [ODM Manufacturers — Quanta / Compal / Pegatron / Wistron](#5-odm-manufacturers)
6. [Delta Electronics and Largan Precision](#6-delta-electronics-and-largan-precision)
7. [HTC and Synnex](#7-htc-and-synnex)
8. [General Taiwan Company Patterns](#8-general-taiwan-company-patterns)
9. [High-Priority Conceptual Questions](#9-high-priority-conceptual-questions)
10. [Coding Challenges from DataLemur / LeetCode](#10-coding-challenges)

---

## PRIORITY LEGEND

| Tag | Meaning |
|-----|---------|
| `[High]` | Almost certainly asked; master these first |
| `[Medium]` | Frequently appears in second rounds or senior roles |
| `[Low]` | Good to know; may appear in written tests or senior architect discussions |

---

## 1. TSMC

**Role types**: Data Analyst, Data Engineer, MIS Engineer, IT Application Developer
**Tech stack**: SQL Server, Oracle, SAP, Python, Tableau
**Interview format**: Online test (SQL + Python) → Technical panel → HR

**Industry context**: TSMC manages billions of wafer production records, yield data per recipe/equipment,
customer order forecasts, and global supply chain data across fabs in Hsinchu, Taichung, Tainan, Arizona,
Japan. SQL is central to fab data analysis, yield reporting, and customer delivery tracking.

---

### TSMC-Q1 `[High]` — Monthly production drop detection

> **Prompt**: Find all chip types where total monthly wafer output dropped more than 25% compared to the previous month. Show the chip type, year, month, current output, previous output, and drop percentage.

```sql
WITH MonthlyProduction AS (
    SELECT
        ChipType,
        YEAR(ProductionDate)        AS Yr,
        MONTH(ProductionDate)       AS Mo,
        SUM(WaferCount)             AS TotalWafers
    FROM WaferProduction
    GROUP BY ChipType, YEAR(ProductionDate), MONTH(ProductionDate)
),
WithPrevious AS (
    SELECT *,
           LAG(TotalWafers) OVER (
               PARTITION BY ChipType
               ORDER BY Yr, Mo
           ) AS PrevMonthWafers
    FROM MonthlyProduction
)
SELECT
    ChipType, Yr, Mo,
    TotalWafers         AS CurrentOutput,
    PrevMonthWafers     AS PreviousOutput,
    ROUND(
        100.0 * (PrevMonthWafers - TotalWafers) / NULLIF(PrevMonthWafers, 0),
    2)                  AS DropPct
FROM WithPrevious
WHERE TotalWafers < PrevMonthWafers * 0.75   -- more than 25% decline
ORDER BY DropPct ASC;
```

**Key concepts tested**: LAG(), NULLIF(), PARTITION BY, percentage calculation, filtering on derived values

---

### TSMC-Q2 `[High]` — Customer revenue contribution with cumulative percentage

> **Prompt**: Calculate each customer's total revenue and their cumulative revenue share (Pareto analysis). Identify customers who together contribute the top 80% of revenue.

```sql
WITH CustomerRevenue AS (
    SELECT CustomerID, SUM(OrderValue) AS TotalRevenue
    FROM Orders
    GROUP BY CustomerID
),
Ranked AS (
    SELECT
        CustomerID,
        TotalRevenue,
        ROUND(100.0 * TotalRevenue / SUM(TotalRevenue) OVER (), 2)   AS RevenuePct,
        ROUND(
            SUM(100.0 * TotalRevenue / SUM(TotalRevenue) OVER ()) OVER (
                ORDER BY TotalRevenue DESC
                ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
            ),
        2)                                                             AS CumulativePct
    FROM CustomerRevenue
)
SELECT CustomerID, TotalRevenue, RevenuePct, CumulativePct,
       CASE WHEN CumulativePct <= 80 THEN 'Top 80%' ELSE 'Long Tail' END AS Segment
FROM Ranked
ORDER BY TotalRevenue DESC;
```

**Key concepts tested**: SUM OVER(), running total window frame, ROWS BETWEEN, business interpretation (Pareto)

---

### TSMC-Q3 `[High]` — Wafer yield rate per production line per quarter

> **Prompt**: Calculate pass/fail counts and yield rate (%) for each production line, broken down by year and quarter.

```sql
SELECT
    ProductionLine,
    YEAR(TestDate)              AS Yr,
    DATEPART(QUARTER, TestDate) AS Qtr,
    COUNT(*)                    AS TotalWafers,
    SUM(CASE WHEN Result = 'PASS' THEN 1 ELSE 0 END)  AS PassCount,
    SUM(CASE WHEN Result = 'FAIL' THEN 1 ELSE 0 END)  AS FailCount,
    ROUND(
        100.0 * SUM(CASE WHEN Result = 'PASS' THEN 1 ELSE 0 END) / COUNT(*),
    2)                          AS YieldRatePct
FROM WaferTest
GROUP BY ProductionLine, YEAR(TestDate), DATEPART(QUARTER, TestDate)
ORDER BY ProductionLine, Yr, Qtr;
```

---

### TSMC-Q4 `[Medium]` — Chip types with yield improving for 3 consecutive months

> **Prompt**: Find chip types where the monthly yield rate increased consecutively for at least 3 months.

```sql
WITH MonthlyYield AS (
    SELECT
        ChipType,
        YEAR(TestDate)  AS Yr,
        MONTH(TestDate) AS Mo,
        ROUND(
            100.0 * SUM(CASE WHEN Result = 'PASS' THEN 1 ELSE 0 END) / COUNT(*),
        2) AS YieldRate
    FROM WaferTest
    GROUP BY ChipType, YEAR(TestDate), MONTH(TestDate)
),
WithLags AS (
    SELECT *,
           LAG(YieldRate, 1) OVER (PARTITION BY ChipType ORDER BY Yr, Mo) AS Prev1,
           LAG(YieldRate, 2) OVER (PARTITION BY ChipType ORDER BY Yr, Mo) AS Prev2
    FROM MonthlyYield
)
SELECT ChipType, Yr, Mo, YieldRate, Prev1, Prev2
FROM WithLags
WHERE YieldRate > Prev1 AND Prev1 > Prev2
ORDER BY ChipType, Yr, Mo;
```

---

### TSMC-Q5 `[Medium]` — Click-through rate analysis (marketing/analytics team)

> **Prompt**: For each marketing campaign, calculate total impressions, total clicks, and CTR (%).

```sql
SELECT
    CampaignID,
    COUNT(*)                                                          AS TotalImpressions,
    SUM(CASE WHEN EventType = 'click' THEN 1 ELSE 0 END)             AS TotalClicks,
    ROUND(
        100.0 * SUM(CASE WHEN EventType = 'click' THEN 1 ELSE 0 END)
              / NULLIF(COUNT(*), 0),
    2)                                                                AS CTR_Pct
FROM MarketingEvents
GROUP BY CampaignID
ORDER BY CTR_Pct DESC;
```

---

### TSMC-Q6 `[Medium]` — Equipment utilization rate per fab per month

> **Prompt**: Calculate how many hours each machine was actively running vs its available capacity per month.

```sql
SELECT
    FabID, MachineID,
    FORMAT(RunDate, 'yyyy-MM')          AS Month,
    SUM(RunHours)                       AS TotalRunHours,
    SUM(AvailableHours)                 AS TotalAvailableHours,
    ROUND(
        100.0 * SUM(RunHours) / NULLIF(SUM(AvailableHours), 0),
    2)                                  AS UtilizationPct
FROM MachineLog
GROUP BY FabID, MachineID, FORMAT(RunDate, 'yyyy-MM')
ORDER BY FabID, MachineID, Month;
```

---

### TSMC Interview Tips
- Yield analysis is the most common SQL topic — understand LAG/LEAD, GROUP BY + window functions
- Always use `NULLIF()` to prevent divide-by-zero in percentage calculations
- TSMC uses Oracle in fab production systems but SQL Server/MySQL for analytics layers
- Expect Python (pandas) alongside SQL in data-focused rounds

---

## 2. MediaTek

**Role types**: Data Analyst, Business Intelligence Analyst, Software Engineer (Data), MIS
**Tech stack**: SQL Server, MySQL, Python, Power BI, Tableau
**Interview format**: Online test (36 MCQs: 12 aptitude + 6 SQL + 3 programming + 5-6 algorithms) → Panel

**Industry context**: MediaTek designs chipsets for smartphones, smart TVs, Wi-Fi routers, and IoT devices.
SQL questions focus on chipset sales analytics, regional demand, product feedback, customer data, and
time-series business metrics.

---

### MediaTek-Q1 `[High]` — Chipset sales by region and quarter with QoQ change

> **Prompt**: Aggregate chipset unit sales by region and quarter. Show the quarter-over-quarter change in units.

```sql
WITH QuarterlySales AS (
    SELECT
        Region,
        YEAR(SaleDate)              AS Yr,
        DATEPART(QUARTER, SaleDate) AS Qtr,
        SUM(Units)                  AS TotalUnits
    FROM ChipsetSales
    GROUP BY Region, YEAR(SaleDate), DATEPART(QUARTER, SaleDate)
)
SELECT
    Region, Yr, Qtr, TotalUnits,
    LAG(TotalUnits) OVER (PARTITION BY Region ORDER BY Yr, Qtr)     AS PrevQtrUnits,
    TotalUnits
        - LAG(TotalUnits) OVER (PARTITION BY Region ORDER BY Yr, Qtr) AS QoQChange,
    ROUND(
        100.0 * (TotalUnits - LAG(TotalUnits) OVER (PARTITION BY Region ORDER BY Yr, Qtr))
              / NULLIF(LAG(TotalUnits) OVER (PARTITION BY Region ORDER BY Yr, Qtr), 0),
    2)                                                               AS QoQGrowthPct
FROM QuarterlySales
ORDER BY Region, Yr, Qtr;
```

---

### MediaTek-Q2 `[High]` — Product star rating average by month

> **Prompt**: For each product, calculate the average star rating and review count grouped by month.

```sql
SELECT
    ProductID,
    FORMAT(ReviewDate, 'yyyy-MM')          AS ReviewMonth,
    ROUND(AVG(CAST(StarRating AS FLOAT)), 2) AS AvgRating,
    COUNT(*)                               AS ReviewCount
FROM ProductReviews
GROUP BY ProductID, FORMAT(ReviewDate, 'yyyy-MM')
ORDER BY ProductID, ReviewMonth;
```

---

### MediaTek-Q3 `[High]` — Filter North America tech companies above revenue threshold

> **Prompt**: List technology companies in North America (USA, Canada, Mexico) with annual revenue over $1 billion, sorted by revenue descending.

```sql
SELECT CompanyName, Country, AnnualRevenue, Industry, HeadquarterCity
FROM Companies
WHERE Country IN ('USA', 'Canada', 'Mexico')
  AND Industry = 'Technology'
  AND AnnualRevenue > 1000000000
ORDER BY AnnualRevenue DESC;
```

---

### MediaTek-Q4 `[Medium]` — Products with declining ratings over 3 consecutive months

> **Prompt**: Identify product IDs where monthly average star rating declined for at least 3 consecutive months. These are candidates for product review.

```sql
WITH MonthlyRating AS (
    SELECT
        ProductID,
        YEAR(ReviewDate)  AS Yr,
        MONTH(ReviewDate) AS Mo,
        ROUND(AVG(CAST(StarRating AS FLOAT)), 2) AS AvgRating
    FROM ProductReviews
    GROUP BY ProductID, YEAR(ReviewDate), MONTH(ReviewDate)
),
WithLags AS (
    SELECT *,
           LAG(AvgRating, 1) OVER (PARTITION BY ProductID ORDER BY Yr, Mo) AS Prev1,
           LAG(AvgRating, 2) OVER (PARTITION BY ProductID ORDER BY Yr, Mo) AS Prev2
    FROM MonthlyRating
)
SELECT DISTINCT ProductID
FROM WithLags
WHERE AvgRating < Prev1 AND Prev1 < Prev2;
```

---

### MediaTek-Q5 `[Medium]` — String parsing: extract domain and username from email

> **Prompt**: From the CustomerEmails table, extract the username (before @) and domain (after @) from each email address.

```sql
SELECT
    Email,
    LEFT(Email, CHARINDEX('@', Email) - 1)                          AS Username,
    SUBSTRING(Email, CHARINDEX('@', Email) + 1, LEN(Email))         AS Domain
FROM CustomerEmails;
```

---

### MediaTek-Q6 `[Medium]` — Timestamp manipulation: orders placed in business hours only

> **Prompt**: Find orders placed during business hours (9 AM to 6 PM, Monday to Friday).

```sql
SELECT OrderID, CustomerID, OrderDate, Amount
FROM Orders
WHERE DATEPART(HOUR, OrderDate) BETWEEN 9 AND 17
  AND DATEPART(WEEKDAY, OrderDate) BETWEEN 2 AND 6   -- 2=Mon, 6=Fri (default DATEFIRST=7)
ORDER BY OrderDate;
```

---

### MediaTek MCQ Topics (Online Screening)
The 6 SQL MCQs in MediaTek's online test commonly cover:

| # | Topic |
|---|-------|
| 1 | Output of a query involving NULL in WHERE clause |
| 2 | Difference between GROUP BY and HAVING |
| 3 | Behavior of LEFT JOIN vs INNER JOIN with NULLs |
| 4 | Which aggregate function ignores NULLs (all except COUNT(*)) |
| 5 | Output of ROW_NUMBER vs RANK vs DENSE_RANK on a tied dataset |
| 6 | Which index type to use for range queries (clustered or B-tree non-clustered) |

---

### MediaTek Interview Tips
- The online test is strictly timed — practice speed on basic SQL MCQs
- NVARCHAR is mandatory for product names in Chinese/multilingual catalogs
- Expect questions combining string functions + date functions in a single query
- Business context: know what chipset demand forecasting means to the semiconductor supply chain

---

## 3. Foxconn (Hon Hai)

**Role types**: MIS Engineer, Database Engineer, IT Application Analyst, Data Analyst
**Tech stack**: SQL Server, Oracle, SAP HANA, C#/.NET backend
**Interview format**: Technical written test + panel interview

**Industry context**: World's largest EMS company. Manufactures iPhones, PlayStation, Xbox, and more.
Manages production lines across 30+ countries. SQL is used for factory MES data, OEE analysis,
supply chain logistics, defect tracking, and SAP ERP integration.

---

### Foxconn-Q1 `[High]` — Production line efficiency vs target per shift

> **Prompt**: For each production line and shift, calculate actual output, target output, efficiency percentage, and flag lines below 90% efficiency.

```sql
SELECT
    LineID, ShiftDate, Shift,
    ActualOutput, TargetOutput,
    ROUND(100.0 * ActualOutput / NULLIF(TargetOutput, 0), 2)     AS EfficiencyPct,
    CASE
        WHEN ActualOutput >= TargetOutput           THEN 'On Target'
        WHEN ActualOutput >= TargetOutput * 0.90    THEN 'Near Target'
        ELSE                                             'Below Target — Action Required'
    END                                                          AS LineStatus
FROM ProductionShift
ORDER BY ShiftDate DESC, EfficiencyPct ASC;
```

---

### Foxconn-Q2 `[High]` — Running total of defects per production line

> **Prompt**: Calculate a running (cumulative) total of defect counts ordered by inspection date for each production line.

```sql
SELECT
    LineID,
    InspectionDate,
    DefectCount,
    SUM(DefectCount) OVER (
        PARTITION BY LineID
        ORDER BY InspectionDate
        ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
    )                   AS CumulativeDefects
FROM QualityInspection
ORDER BY LineID, InspectionDate;
```

---

### Foxconn-Q3 `[High]` — Top 3 defect types per factory per month

> **Prompt**: Rank defect types within each factory-month combination. Return only the top 3 most frequent defect types.

```sql
SELECT FactoryID, DefectMonth, DefectType, DefectCount, rnk
FROM (
    SELECT
        FactoryID,
        FORMAT(InspectionDate, 'yyyy-MM')  AS DefectMonth,
        DefectType,
        COUNT(*)                           AS DefectCount,
        DENSE_RANK() OVER (
            PARTITION BY FactoryID, FORMAT(InspectionDate, 'yyyy-MM')
            ORDER BY COUNT(*) DESC
        )                                  AS rnk
    FROM DefectLog
    GROUP BY FactoryID, FORMAT(InspectionDate, 'yyyy-MM'), DefectType
) ranked
WHERE rnk <= 3
ORDER BY FactoryID, DefectMonth, rnk;
```

---

### Foxconn-Q4 `[High]` — Supplier on-time delivery performance

> **Prompt**: Calculate total orders, late deliveries, on-time percentage, and average delay days per supplier.

```sql
SELECT
    v.VendorName,
    COUNT(po.POID)                                                              AS TotalOrders,
    SUM(CASE WHEN po.ActualDelivery > po.ExpectedDelivery THEN 1 ELSE 0 END)   AS LateDeliveries,
    ROUND(
        100.0 * SUM(CASE WHEN po.ActualDelivery <= po.ExpectedDelivery THEN 1 ELSE 0 END)
              / COUNT(po.POID),
    2)                                                                          AS OnTimePct,
    ROUND(
        AVG(CAST(DATEDIFF(DAY, po.ExpectedDelivery, po.ActualDelivery) AS FLOAT)),
    1)                                                                          AS AvgDelayDays
FROM PurchaseOrders po
JOIN Vendors v ON po.VendorID = v.VendorID
GROUP BY v.VendorName
ORDER BY OnTimePct ASC;
```

---

### Foxconn-Q5 `[Medium]` — Equipment overdue for maintenance

> **Prompt**: Find machines that have passed their scheduled maintenance date. Show how many days overdue they are.

```sql
SELECT
    MachineID, Location, LastMaintenanceDate,
    MaintenanceIntervalDays,
    DATEADD(DAY, MaintenanceIntervalDays, LastMaintenanceDate)      AS DueDate,
    DATEDIFF(
        DAY,
        DATEADD(DAY, MaintenanceIntervalDays, LastMaintenanceDate),
        CAST(GETDATE() AS DATE)
    )                                                               AS DaysOverdue
FROM Equipment
WHERE DATEADD(DAY, MaintenanceIntervalDays, LastMaintenanceDate) < CAST(GETDATE() AS DATE)
ORDER BY DaysOverdue DESC;
```

---

### Foxconn-Q6 `[Medium]` — Department headcount and salary breakdown

> **Prompt**: For each department, show headcount, minimum, maximum, and average salary, plus total salary budget.

```sql
SELECT
    d.DepartmentName,
    COUNT(e.EmployeeID)         AS HeadCount,
    MIN(e.Salary)               AS MinSalary,
    MAX(e.Salary)               AS MaxSalary,
    ROUND(AVG(e.Salary), 2)     AS AvgSalary,
    SUM(e.Salary)               AS TotalBudget
FROM Employee e
JOIN Department d ON e.DepartmentID = d.DepartmentID
GROUP BY d.DepartmentName
ORDER BY TotalBudget DESC;
```

---

### Foxconn-Q7 `[Medium]` — OEE (Overall Equipment Effectiveness) calculation

> **Prompt**: OEE = Availability × Performance × Quality. Calculate OEE per machine for the current month.

```sql
SELECT
    MachineID,
    ROUND(SUM(RunHours)     / NULLIF(SUM(AvailableHours), 0),  4)  AS Availability,
    ROUND(SUM(ActualOutput) / NULLIF(SUM(TheoreticalOutput), 0), 4) AS Performance,
    ROUND(SUM(GoodUnits)    / NULLIF(SUM(ActualOutput), 0),    4)  AS Quality,
    ROUND(
        (SUM(RunHours)     / NULLIF(SUM(AvailableHours), 0))  *
        (SUM(ActualOutput) / NULLIF(SUM(TheoreticalOutput), 0)) *
        (SUM(GoodUnits)    / NULLIF(SUM(ActualOutput), 0))     * 100,
    2)                                                             AS OEE_Pct
FROM MachineProductionLog
WHERE YEAR(LogDate) = YEAR(GETDATE()) AND MONTH(LogDate) = MONTH(GETDATE())
GROUP BY MachineID
ORDER BY OEE_Pct ASC;
```

---

### Foxconn Interview Tips
- OEE and defect/yield metrics are almost always tested — memorize the formulas
- Know how to write running totals and moving averages (window functions)
- Foxconn uses SAP ERP; understanding purchase order and work order table structures helps
- SQL Server stored procedures are tested for MIS roles — write one cleanly under time pressure

---

## 4. ASUS and Acer

**Role types**: MIS Engineer, BI Analyst, Data Engineer, IT Developer
**Tech stack**: SQL Server, Oracle, SAP, Power BI, Excel
**Interview format**: Written SQL test + behavioral + technical panel

**Industry context**: PC, laptop, server, gaming hardware brands. Key SQL domains: product sales analytics,
warranty & RMA management, customer support ticketing, inventory and channel management.

---

### ASUS/Acer-Q1 `[High]` — Best-selling product per category (last 3 months)

> **Prompt**: Find the single best-selling product by quantity sold within each product category for the last 3 months.

```sql
SELECT Category, ProductID, ProductName, TotalSold
FROM (
    SELECT
        p.Category, p.ProductID, p.ProductName,
        SUM(od.Quantity)    AS TotalSold,
        RANK() OVER (
            PARTITION BY p.Category
            ORDER BY SUM(od.Quantity) DESC
        )                   AS rnk
    FROM OrderDetails od
    JOIN Products p ON od.ProductID = p.ProductID
    JOIN Orders o   ON od.OrderID   = o.OrderID
    WHERE o.OrderDate >= DATEADD(MONTH, -3, GETDATE())
    GROUP BY p.Category, p.ProductID, p.ProductName
) t
WHERE rnk = 1
ORDER BY Category;
```

---

### ASUS/Acer-Q2 `[High]` — Inventory alert: products below reorder point

> **Prompt**: List all products where current stock is below the configured reorder point. Show the shortfall quantity.

```sql
SELECT
    p.ProductID, p.ProductName, p.Category,
    i.CurrentStock,
    p.ReorderPoint,
    p.ReorderPoint - i.CurrentStock       AS ShortfallQty,
    p.UnitCost * (p.ReorderPoint - i.CurrentStock) AS EstimatedReplenishmentCost
FROM Products p
JOIN Inventory i ON p.ProductID = i.ProductID
WHERE i.CurrentStock < p.ReorderPoint
ORDER BY ShortfallQty DESC;
```

---

### ASUS/Acer-Q3 `[High]` — Customer support SLA: average resolution time per category

> **Prompt**: Calculate average ticket resolution time (in hours) per issue category. Flag categories where average resolution exceeds 24 hours.

```sql
SELECT
    Category,
    COUNT(*)                                                                AS TotalTickets,
    ROUND(
        AVG(CAST(DATEDIFF(MINUTE, CreatedAt, ResolvedAt) AS FLOAT)) / 60.0,
    1)                                                                      AS AvgResolutionHours,
    SUM(CASE WHEN DATEDIFF(HOUR, CreatedAt, ResolvedAt) > 24 THEN 1 ELSE 0 END) AS BreachedSLA,
    CASE
        WHEN AVG(DATEDIFF(MINUTE, CreatedAt, ResolvedAt)) / 60.0 > 24 THEN 'SLA Breached'
        ELSE 'Within SLA'
    END                                                                     AS SLAStatus
FROM SupportTickets
WHERE ResolvedAt IS NOT NULL
GROUP BY Category
ORDER BY AvgResolutionHours DESC;
```

---

### ASUS/Acer-Q4 `[Medium]` — Warranty claim rate per product model per year

> **Prompt**: Calculate warranty claim rate as a percentage of units sold, per product model per year.

```sql
SELECT
    p.ModelName,
    YEAR(w.ClaimDate)                       AS ClaimYear,
    COUNT(w.ClaimID)                        AS TotalClaims,
    s.UnitsSold,
    ROUND(100.0 * COUNT(w.ClaimID) / NULLIF(s.UnitsSold, 0), 2) AS ClaimRatePct
FROM WarrantyClaims w
JOIN Products p ON w.ProductID = p.ProductID
JOIN (
    SELECT ProductID, YEAR(SaleDate) AS SaleYear, SUM(Quantity) AS UnitsSold
    FROM SalesData
    GROUP BY ProductID, YEAR(SaleDate)
) s ON p.ProductID = s.ProductID AND YEAR(w.ClaimDate) = s.SaleYear
GROUP BY p.ModelName, YEAR(w.ClaimDate), s.UnitsSold
ORDER BY ClaimRatePct DESC;
```

---

### ASUS/Acer-Q5 `[Medium]` — Month-over-month sales growth per product line

> **Prompt**: Show monthly revenue per product line and the percentage growth compared to the previous month.

```sql
WITH MonthlyRevenue AS (
    SELECT
        p.ProductLine,
        YEAR(o.OrderDate)  AS Yr,
        MONTH(o.OrderDate) AS Mo,
        SUM(od.Quantity * od.UnitPrice) AS Revenue
    FROM OrderDetails od
    JOIN Products p ON od.ProductID = p.ProductID
    JOIN Orders o   ON od.OrderID   = o.OrderID
    GROUP BY p.ProductLine, YEAR(o.OrderDate), MONTH(o.OrderDate)
)
SELECT
    ProductLine, Yr, Mo, Revenue,
    LAG(Revenue) OVER (PARTITION BY ProductLine ORDER BY Yr, Mo) AS PrevRevenue,
    ROUND(
        100.0 * (Revenue - LAG(Revenue) OVER (PARTITION BY ProductLine ORDER BY Yr, Mo))
              / NULLIF(LAG(Revenue) OVER (PARTITION BY ProductLine ORDER BY Yr, Mo), 0),
    2)                                                           AS MoMGrowthPct
FROM MonthlyRevenue
ORDER BY ProductLine, Yr, Mo;
```

---

### ASUS/Acer-Q6 `[Medium]` — Repeat customers vs new customers per month

> **Prompt**: For each month, count how many unique customers placed their first order ever (new) vs had ordered before (returning).

```sql
WITH FirstOrder AS (
    SELECT CustomerID, MIN(OrderDate) AS FirstOrderDate
    FROM Orders
    GROUP BY CustomerID
)
SELECT
    FORMAT(o.OrderDate, 'yyyy-MM')   AS OrderMonth,
    COUNT(DISTINCT CASE WHEN FORMAT(o.OrderDate,'yyyy-MM') = FORMAT(f.FirstOrderDate,'yyyy-MM')
                        THEN o.CustomerID END) AS NewCustomers,
    COUNT(DISTINCT CASE WHEN FORMAT(o.OrderDate,'yyyy-MM') > FORMAT(f.FirstOrderDate,'yyyy-MM')
                        THEN o.CustomerID END) AS ReturningCustomers
FROM Orders o
JOIN FirstOrder f ON o.CustomerID = f.CustomerID
GROUP BY FORMAT(o.OrderDate, 'yyyy-MM')
ORDER BY OrderMonth;
```

---

## 5. ODM Manufacturers

> **Companies**: Quanta Computer · Compal Electronics · Pegatron · Wistron
>
> **Roles**: MIS Engineer, Database Developer, Manufacturing IT, ERP Developer
> **Industry**: Laptop/server ODM. Manages BOM, MES, production planning, and global logistics data.

---

### ODM-Q1 `[High]` — BOM explosion using recursive CTE

> **Prompt**: Given a Bill of Materials table (ParentID, ComponentID, Quantity), recursively expand all components of a given finished product. Show total required quantity for each sub-component.

```sql
WITH BOM_Explode AS (
    -- Anchor: direct components of the product
    SELECT
        ParentID, ComponentID,
        Quantity,
        1                                              AS Level,
        CAST(ComponentID AS NVARCHAR(500))             AS BOMPath
    FROM BillOfMaterials
    WHERE ParentID = @ProductID

    UNION ALL

    -- Recursive: sub-components
    SELECT
        b.ParentID, b.ComponentID,
        b.Quantity * cte.Quantity   AS Quantity,
        cte.Level + 1,
        cte.BOMPath + N' > ' + CAST(b.ComponentID AS NVARCHAR(500))
    FROM BillOfMaterials b
    INNER JOIN BOM_Explode cte ON b.ParentID = cte.ComponentID
)
SELECT
    ComponentID,
    Level,
    SUM(Quantity)   AS TotalRequired,
    MIN(BOMPath)    AS SamplePath
FROM BOM_Explode
GROUP BY ComponentID, Level
ORDER BY Level, ComponentID
OPTION (MAXRECURSION 20);
```

**Key concepts tested**: Recursive CTE, MAXRECURSION, quantity multiplication through levels

---

### ODM-Q2 `[High]` — MES: work orders not completed on time

> **Prompt**: Find all work orders that either missed their planned end date or are still in progress past their planned end date. Show how many hours they are late.

```sql
SELECT
    WorkOrderID, ProductID, LineID,
    PlannedStartDate, PlannedEndDate, ActualEndDate,
    CASE
        WHEN ActualEndDate IS NULL                    THEN 'In Progress'
        WHEN ActualEndDate > PlannedEndDate           THEN 'Completed Late'
        ELSE                                               'Completed On Time'
    END                                                     AS CompletionStatus,
    CASE
        WHEN ActualEndDate IS NULL
            THEN DATEDIFF(HOUR, PlannedEndDate, GETDATE())
        WHEN ActualEndDate > PlannedEndDate
            THEN DATEDIFF(HOUR, PlannedEndDate, ActualEndDate)
        ELSE 0
    END                                                     AS HoursLate
FROM WorkOrders
WHERE PlannedEndDate < GETDATE()
ORDER BY HoursLate DESC;
```

---

### ODM-Q3 `[High]` — First-pass yield (FPY) per work center

> **Prompt**: Calculate what percentage of units pass quality inspection on the first attempt per work center.

```sql
SELECT
    WorkCenterID,
    COUNT(*)                                                               AS TotalUnits,
    SUM(CASE WHEN PassOnFirstAttempt = 1 THEN 1 ELSE 0 END)               AS FirstPassUnits,
    SUM(CASE WHEN PassOnFirstAttempt = 0 THEN 1 ELSE 0 END)               AS FailedFirstAttempt,
    ROUND(
        100.0 * SUM(CASE WHEN PassOnFirstAttempt = 1 THEN 1 ELSE 0 END)
              / COUNT(*),
    2)                                                                     AS FPY_Pct
FROM QualityResults
GROUP BY WorkCenterID
ORDER BY FPY_Pct ASC;
```

---

### ODM-Q4 `[Medium]` — Inventory turnover rate

> **Prompt**: Calculate how many times inventory was consumed relative to average stock level in a given date range.

```sql
SELECT
    ProductID,
    SUM(QuantityConsumed)                                   AS TotalConsumed,
    ROUND(AVG(CAST(StockLevel AS FLOAT)), 2)                AS AvgInventory,
    ROUND(
        CAST(SUM(QuantityConsumed) AS FLOAT)
        / NULLIF(AVG(CAST(StockLevel AS FLOAT)), 0),
    2)                                                      AS InventoryTurnover
FROM InventoryHistory
WHERE RecordDate BETWEEN @StartDate AND @EndDate
GROUP BY ProductID
ORDER BY InventoryTurnover ASC;
```

---

### ODM-Q5 `[Medium]` — Slow-moving inventory: components with no consumption in 90 days

> **Prompt**: Find all components that have had zero consumption in the last 90 days. Show their stock value.

```sql
SELECT
    c.ComponentID, c.ComponentName, c.Category,
    c.CurrentStock, c.UnitCost,
    c.CurrentStock * c.UnitCost     AS TotalStockValue,
    MAX(cl.ConsumptionDate)         AS LastConsumedDate
FROM Components c
LEFT JOIN ConsumptionLog cl ON c.ComponentID = cl.ComponentID
                            AND cl.ConsumptionDate >= DATEADD(DAY, -90, GETDATE())
WHERE cl.ComponentID IS NULL
GROUP BY c.ComponentID, c.ComponentName, c.Category, c.CurrentStock, c.UnitCost
ORDER BY TotalStockValue DESC;
```

---

### ODM-Q6 `[Medium]` — Production planning: daily capacity vs demand gap

> **Prompt**: For each production line, compare planned daily capacity against forecasted demand and flag where demand exceeds capacity.

```sql
SELECT
    LineID, PlanDate,
    DailyCapacity, ForecastedDemand,
    ForecastedDemand - DailyCapacity    AS CapacityGap,
    CASE
        WHEN ForecastedDemand > DailyCapacity THEN 'Overloaded — Reschedule Required'
        WHEN ForecastedDemand > DailyCapacity * 0.85 THEN 'Near Capacity'
        ELSE 'Capacity Available'
    END                                 AS PlanningStatus
FROM ProductionPlan
WHERE PlanDate >= CAST(GETDATE() AS DATE)
ORDER BY PlanDate, CapacityGap DESC;
```

---

## 6. Delta Electronics and Largan Precision

**Role types**: MIS Engineer, Manufacturing IT, Quality Engineer (Data), BI Developer
**Industry**: Power management components (Delta), optical lenses (Largan). Both run high-precision
manufacturing where statistical quality metrics and anomaly detection are central SQL use cases.

---

### Delta/Largan-Q1 `[High]` — SPC: measurements outside 3-sigma control limits

> **Prompt**: Find all measurements that fall outside ±3 standard deviations from the process mean (statistical process control outlier detection).

```sql
WITH ProcessStats AS (
    SELECT
        ProcessID,
        AVG(CAST(Measurement AS FLOAT))   AS MeanValue,
        STDEV(Measurement)                AS StdDevValue
    FROM QualityMeasurements
    GROUP BY ProcessID
)
SELECT
    qm.ProcessID, qm.MeasurementID, qm.MeasurementTime,
    qm.Measurement,
    ROUND(ps.MeanValue, 4)                                          AS ProcessMean,
    ROUND(ps.StdDevValue, 4)                                        AS ProcessStdDev,
    ROUND(ps.MeanValue - 3 * ps.StdDevValue, 4)                    AS LowerControlLimit,
    ROUND(ps.MeanValue + 3 * ps.StdDevValue, 4)                    AS UpperControlLimit,
    ROUND(
        ABS(qm.Measurement - ps.MeanValue) / NULLIF(ps.StdDevValue, 0),
    2)                                                              AS SigmaDeviation,
    CASE
        WHEN qm.Measurement < ps.MeanValue - 3 * ps.StdDevValue THEN 'Below LCL'
        WHEN qm.Measurement > ps.MeanValue + 3 * ps.StdDevValue THEN 'Above UCL'
        ELSE 'In Control'
    END                                                             AS ControlStatus
FROM QualityMeasurements qm
JOIN ProcessStats ps ON qm.ProcessID = ps.ProcessID
WHERE ABS(qm.Measurement - ps.MeanValue) > 3 * ps.StdDevValue
ORDER BY SigmaDeviation DESC;
```

**Key concept**: `STDEV()` is a SQL Server aggregate function; `ABS()` for absolute value; divide by NULLIF to prevent zero-division

---

### Delta/Largan-Q2 `[High]` — Shift defect rate alert: flag when rate exceeds 2%

> **Prompt**: For each production shift, calculate the defect rate and immediately flag any shift exceeding 2% defect rate.

```sql
SELECT
    ShiftID, ShiftDate, Factory, LineID,
    TotalProduced, TotalDefects,
    ROUND(100.0 * TotalDefects / NULLIF(TotalProduced, 0), 3)    AS DefectRatePct,
    CASE
        WHEN 100.0 * TotalDefects / NULLIF(TotalProduced, 0) > 2 THEN 'ALERT — Exceeds 2% Threshold'
        WHEN 100.0 * TotalDefects / NULLIF(TotalProduced, 0) > 1 THEN 'Warning — Approaching Limit'
        ELSE 'Normal'
    END                                                          AS QualityAlert
FROM ProductionShiftSummary
ORDER BY DefectRatePct DESC;
```

---

### Delta/Largan-Q3 `[Medium]` — Process capability index (Cpk) approximation

> **Prompt**: Calculate a Cpk proxy per process (how centered the process is within spec limits). Lower = less capable.

```sql
WITH ProcessStats AS (
    SELECT
        ProcessID,
        AVG(CAST(Measurement AS FLOAT))    AS Mean,
        STDEV(Measurement)                 AS StdDev,
        MIN(SpecLowerLimit)                AS LSL,
        MIN(SpecUpperLimit)                AS USL
    FROM QualityMeasurements
    JOIN ProcessSpecs USING (ProcessID)
    GROUP BY ProcessID
)
SELECT
    ProcessID,
    ROUND(Mean, 4)    AS ProcessMean,
    ROUND(StdDev, 4)  AS ProcessStdDev,
    LSL, USL,
    ROUND(
        CASE
            WHEN StdDev = 0 THEN NULL
            ELSE LEAST(
                (USL - Mean) / (3 * StdDev),
                (Mean - LSL) / (3 * StdDev)
            )
        END,
    3)                AS Cpk_Approx
FROM ProcessStats
ORDER BY Cpk_Approx ASC;
```

> Note: SQL Server does not have `LEAST()` natively before 2022. Use `CASE WHEN / IIF` for older versions.

---

### Delta/Largan-Q4 `[Medium]` — Energy consumption anomaly detection (Delta-specific)

> **Prompt**: Find production hours where energy consumption per unit produced was more than 50% above the machine's historical average.

```sql
WITH MachineBaseline AS (
    SELECT MachineID,
           AVG(CAST(EnergyKWh AS FLOAT) / NULLIF(UnitsProduced, 0)) AS AvgEnergyPerUnit
    FROM EnergyLog
    GROUP BY MachineID
)
SELECT
    el.MachineID, el.LogDate, el.EnergyKWh, el.UnitsProduced,
    ROUND(CAST(el.EnergyKWh AS FLOAT) / NULLIF(el.UnitsProduced, 0), 4) AS ActualEnergyPerUnit,
    ROUND(mb.AvgEnergyPerUnit, 4)                                        AS BaselineEnergyPerUnit
FROM EnergyLog el
JOIN MachineBaseline mb ON el.MachineID = mb.MachineID
WHERE CAST(el.EnergyKWh AS FLOAT) / NULLIF(el.UnitsProduced, 0) > mb.AvgEnergyPerUnit * 1.5
ORDER BY ActualEnergyPerUnit DESC;
```

---

## 7. HTC and Synnex

**Role types**: Data Analyst, MIS, BI Developer, CRM Data Analyst
**Industry**: HTC = VR/mobile hardware; Synnex = IT product distribution and channel management.
SQL questions focus on channel sales, partner performance, product lifecycle, and CRM analytics.

---

### HTC/Synnex-Q1 `[High]` — Sales by channel partner tier

> **Prompt**: Compare total sales, partner count, and market share percentage across Gold, Silver, and Bronze partner tiers.

```sql
SELECT
    PartnerTier,
    COUNT(DISTINCT PartnerID)                                            AS PartnerCount,
    SUM(SalesAmount)                                                     AS TierRevenue,
    ROUND(AVG(SalesAmount), 2)                                           AS AvgRevenuePerPartner,
    ROUND(
        100.0 * SUM(SalesAmount) / SUM(SUM(SalesAmount)) OVER (),
    2)                                                                   AS TierSharePct
FROM PartnerSales
GROUP BY PartnerTier
ORDER BY TierRevenue DESC;
```

---

### HTC/Synnex-Q2 `[High]` — Product lifecycle detection: declining sales for 3+ consecutive months

> **Prompt**: Identify products in the decline phase — those with 3 or more months of consecutive falling unit sales.

```sql
WITH MonthlySales AS (
    SELECT
        ProductID,
        YEAR(SaleDate)  AS Yr,
        MONTH(SaleDate) AS Mo,
        SUM(Quantity)   AS Units
    FROM Sales
    GROUP BY ProductID, YEAR(SaleDate), MONTH(SaleDate)
),
WithLags AS (
    SELECT *,
           LAG(Units, 1) OVER (PARTITION BY ProductID ORDER BY Yr, Mo) AS M1_Prev,
           LAG(Units, 2) OVER (PARTITION BY ProductID ORDER BY Yr, Mo) AS M2_Prev,
           LAG(Units, 3) OVER (PARTITION BY ProductID ORDER BY Yr, Mo) AS M3_Prev
    FROM MonthlySales
)
SELECT DISTINCT ProductID, 'Declining — 3+ Months' AS LifecyclePhase
FROM WithLags
WHERE Units < M1_Prev AND M1_Prev < M2_Prev AND M2_Prev < M3_Prev;
```

---

### HTC/Synnex-Q3 `[Medium]` — Customer churn identification

> **Prompt**: Find customers who placed at least one order in the previous 6 months but have had zero orders in the most recent 3 months.

```sql
WITH RecentOrders AS (
    SELECT DISTINCT CustomerID
    FROM Orders
    WHERE OrderDate >= DATEADD(MONTH, -3, GETDATE())
),
PreviousOrders AS (
    SELECT DISTINCT CustomerID
    FROM Orders
    WHERE OrderDate BETWEEN DATEADD(MONTH, -6, GETDATE()) AND DATEADD(MONTH, -3, GETDATE())
)
SELECT p.CustomerID, c.CustomerName, c.Email
FROM PreviousOrders p
LEFT JOIN RecentOrders r ON p.CustomerID = r.CustomerID
JOIN Customers c          ON p.CustomerID = c.CustomerID
WHERE r.CustomerID IS NULL
ORDER BY c.CustomerName;
```

---

### HTC/Synnex-Q4 `[Medium]` — Product return/RMA rate per model

> **Prompt**: Calculate the return rate (%) per product model — total returns vs total units sold.

```sql
SELECT
    p.ModelName,
    SUM(s.QuantitySold)                                                 AS TotalSold,
    COUNT(r.ReturnID)                                                   AS TotalReturns,
    ROUND(100.0 * COUNT(r.ReturnID) / NULLIF(SUM(s.QuantitySold), 0), 2) AS ReturnRatePct
FROM Products p
JOIN SalesData s  ON p.ProductID = s.ProductID
LEFT JOIN Returns r ON p.ProductID = r.ProductID
GROUP BY p.ModelName
ORDER BY ReturnRatePct DESC;
```

---

## 8. General Taiwan Company Patterns

### Pattern A — ERP Data Queries (SAP SQL backend)

Most large Taiwan companies (TSMC, Foxconn, Delta, Acer) run SAP ERP. MIS interviews often involve
joining ERP-style tables.

```sql
-- Open purchase order value by vendor (SAP-style table naming)
SELECT
    v.VendorName,
    COUNT(po.POID)                          AS OpenOrders,
    SUM(pol.Quantity * pol.UnitPrice)       AS OpenOrderValue,
    MIN(po.ExpectedDelivery)               AS EarliestDue
FROM PurchaseOrders po
JOIN PurchaseOrderLines pol ON po.POID    = pol.POID
JOIN Vendors v              ON po.VendorID = v.VendorID
WHERE po.Status = 'Open'
GROUP BY v.VendorName
ORDER BY OpenOrderValue DESC;
```

---

### Pattern B — IoT / Industry 4.0 Time-Series Data

Industry 4.0 adoption is widespread across Taiwan manufacturers. Expect sensor data aggregation questions.

```sql
-- Hourly average sensor reading with anomaly flag
SELECT
    MachineID,
    DATEADD(HOUR, DATEDIFF(HOUR, 0, ReadingTime), 0)   AS HourBucket,
    ROUND(AVG(CAST(SensorValue AS FLOAT)), 2)           AS AvgReading,
    ROUND(MIN(SensorValue), 2)                          AS MinReading,
    ROUND(MAX(SensorValue), 2)                          AS MaxReading,
    COUNT(*)                                            AS SampleCount,
    CASE
        WHEN AVG(CAST(SensorValue AS FLOAT)) > 85 THEN 'High Temp Alert'
        WHEN MIN(SensorValue) < 10              THEN 'Low Reading Alert'
        ELSE 'Normal'
    END                                                 AS AlertStatus
FROM SensorReadings
GROUP BY MachineID, DATEADD(HOUR, DATEDIFF(HOUR, 0, ReadingTime), 0)
ORDER BY MachineID, HourBucket;
```

---

### Pattern C — Stored Procedure Design (MIS Developer Roles)

Taiwan MIS roles typically require candidates to write a full stored procedure during the interview.

```sql
CREATE PROCEDURE usp_GetDepartmentPerformanceReport
    @DeptID    INT,
    @StartDate DATE,
    @EndDate   DATE
AS
BEGIN
    SET NOCOUNT ON;

    IF @StartDate > @EndDate
    BEGIN
        RAISERROR('StartDate cannot be after EndDate.', 16, 1);
        RETURN;
    END;

    SELECT
        e.EmployeeID,
        e.Name,
        e.Title,
        COUNT(t.TaskID)                                       AS TasksCompleted,
        ROUND(AVG(CAST(t.Score AS FLOAT)), 2)                 AS AvgScore,
        DENSE_RANK() OVER (ORDER BY AVG(CAST(t.Score AS FLOAT)) DESC) AS PerfRank
    FROM Employee e
    LEFT JOIN TaskCompletion t
        ON  e.EmployeeID    = t.EmployeeID
        AND t.CompletedDate BETWEEN @StartDate AND @EndDate
    WHERE e.DepartmentID = @DeptID
    GROUP BY e.EmployeeID, e.Name, e.Title;
END;
GO
```

---

### Pattern D — Multi-table Join Design Questions

Interviewers often ask: *"Given these 5 tables, write a query that returns X"* without showing table definitions.
Practice identifying which join type is needed before writing code.

**Decision guide for join type selection**:

| Scenario | Join type |
|----------|-----------|
| Only rows that match on both sides | INNER JOIN |
| All items, even if no orders exist | LEFT JOIN from items table |
| Find items with NO orders | LEFT JOIN + WHERE right.ID IS NULL |
| Find common customers between two databases | INTERSECT |
| All employees hierarchy | Recursive CTE + self-join |
| Aggregate without losing zero-count rows | LEFT JOIN before GROUP BY |

---

## 9. High-Priority Conceptual Questions

These are the most common verbal/whiteboard questions asked in panel interviews at Taiwan-based tech firms.

---

**C-Q1 `[High]` — What database design would you choose for a Manufacturing Execution System (MES)?**

> **Recommended approach**:
> - **OLTP schema** for real-time shop floor: WorkOrders, Operations, Resources, QualityResults — normalized to 3NF
> - **Star schema** for reporting/BI:
>   - Fact: `FactProduction` (WorkOrderID, MachineID, ShiftID, ProductID, DateID, Qty, Defects, RunHours)
>   - Dims: `DimDate`, `DimMachine`, `DimProduct`, `DimShift`, `DimFactory`
> - **Partitioning**: partition FactProduction by ProductionDate — enables fast range queries and archival
> - **Columnstore index** on fact table — optimal for aggregation-heavy BI queries
> - **Row-Level Security**: filter data by factory/line for multi-plant deployments
> - **Always On AG**: production writes to primary; reports run on readable secondary

---

**C-Q2 `[High]` — A production report runs slowly during shift change (peak insert load). How do you fix it?**

> Step-by-step resolution:
> 1. Capture actual execution plan — look for table scans, key lookups
> 2. Add covering index on date + line columns (INCLUDE report columns)
> 3. Enable **Read Committed Snapshot Isolation (RCSI)** — report reads don't block production inserts
> 4. Move the report query to a readable **Always On AG secondary** — completely separate I/O
> 5. Pre-aggregate into a summary table via SQL Agent job every 15 minutes
> 6. Use **Query Store** to force a known good plan and detect regressions after deployments

---

**C-Q3 `[High]` — How do you handle concurrent inserts from 50 production lines simultaneously without blocking?**

> - Enable **RCSI** at database level — eliminates read-write lock conflicts
> - Use a narrow **INT IDENTITY primary key** — minimizes last-page insert contention (hotspot)
> - Alternatively: **sequential GUID** (NEWSEQUENTIALID) or partition by LineID to spread writes
> - For extreme throughput: **In-Memory OLTP** (DURABILITY = SCHEMA_AND_DATA) — no latch/lock contention
> - Batch small inserts via **Table-Valued Parameters (TVP)** to reduce round-trips

---

**C-Q4 `[High]` — You need to archive 3 years of production data. What is your approach?**

> | Approach | Best when |
> |---|---|
> | **Temporal Tables** | Data must remain queryable via `FOR SYSTEM_TIME AS OF` |
> | **Partition Switching** | Need near-zero downtime; table is already partitioned by date |
> | **Scheduled ETL** | Move to ArchiveDB nightly, delete from OLTP in batches |
> | **Stretch Database (Azure)** | Budget available; transparent cold data offload to Azure SQL |
>
> Best for most Taiwan manufacturers: **Partition Switching + separate ArchiveDB**
> - Switch old partition out in milliseconds
> - Archive DB on cheaper storage tier (less SAN, more NAS/blob)
> - OLTP table stays small → faster queries, smaller indexes

---

**C-Q5 `[High]` — How do you ensure data consistency across multiple factory sites?**

> - **Transactional Replication**: near real-time sync to HQ reporting DB (low latency, one-directional)
> - **Conflict-free primary keys**: each site uses plant-prefixed IDs or GUID to prevent PK collision
> - **Distributed transactions (MSDTC)**: use only for critical cross-site writes — high overhead
> - **Change Data Capture (CDC)**: async, lightweight, captures all row-level changes from transaction log
> - **Always On AG** with synchronous commit between critical sites for zero data loss

---

**C-Q6 `[Medium]` — What is your approach to schema migration in a zero-downtime production system?**

> **Safe column addition** (SQL Server 2012+): adding a nullable column or a NOT NULL column with a DEFAULT is a metadata-only operation — instant, no table lock.
>
> **Safe column rename** (zero-downtime strategy):
> 1. Add the new column alongside the old one
> 2. Deploy code to write to BOTH old and new columns; read from the old one
> 3. Backfill new column from old in batches (`UPDATE TOP 5000 ... WHERE new_col IS NULL`)
> 4. Deploy code to read from new column
> 5. Deploy code to stop writing to old column
> 6. Drop old column
>
> **Tools used in Taiwan companies**: Redgate SQL Compare, SSDT DACPAC, Flyway, custom migration scripts in Git

---

**C-Q7 `[Medium]` — What is the difference between CDC, Change Tracking, and Temporal Tables?**

> | Feature | CDC | Change Tracking | Temporal Tables |
> |---|---|---|---|
> | Captures before/after values | Yes | No (key only) | Yes |
> | Latency | Async (seconds) | Sync | Sync |
> | Storage overhead | High (change tables) | Low | Medium (history table) |
> | Query history | Log-based | No time travel | `FOR SYSTEM_TIME AS OF` |
> | Use case | ETL, data warehouse | Sync/detect changes | Audit trail, point-in-time |
> | SQL Agent required | Yes | No | No |

---

## 10. Coding Challenges

These challenges appear on DataLemur, LeetCode, and company online tests used by Taiwan firms.

---

### Challenge 1 — Market share per product category `[High]`

> **Prompt**: For each product category, calculate total revenue and its percentage share of overall company revenue.

```sql
SELECT
    Category,
    SUM(SalesAmount)                                                        AS CategoryRevenue,
    SUM(SUM(SalesAmount)) OVER ()                                           AS TotalRevenue,
    ROUND(
        100.0 * SUM(SalesAmount) / NULLIF(SUM(SUM(SalesAmount)) OVER (), 0),
    2)                                                                      AS MarketSharePct
FROM Sales s
JOIN Products p ON s.ProductID = p.ProductID
GROUP BY Category
ORDER BY CategoryRevenue DESC;
```

---

### Challenge 2 — Active every day in the past 7 days `[High]`

> **Prompt**: Find all users/workers who logged in or were active every single day in the past 7 days.

```sql
SELECT UserID
FROM ActivityLog
WHERE ActivityDate >= CAST(DATEADD(DAY, -6, GETDATE()) AS DATE)
  AND ActivityDate <= CAST(GETDATE() AS DATE)
GROUP BY UserID
HAVING COUNT(DISTINCT ActivityDate) = 7;
```

---

### Challenge 3 — 7-day rolling average of daily production `[High]`

> **Prompt**: Calculate a 7-day rolling average of daily production output to smooth short-term fluctuations.

```sql
SELECT
    ProductionDate,
    DailyOutput,
    ROUND(
        AVG(CAST(DailyOutput AS FLOAT)) OVER (
            ORDER BY ProductionDate
            ROWS BETWEEN 6 PRECEDING AND CURRENT ROW
        ),
    2)                  AS RollingAvg7Day
FROM DailyProduction
ORDER BY ProductionDate;
```

---

### Challenge 4 — Top 2 performers per department `[High]`

> **Prompt**: Rank employees within each department by performance score and return only the top 2.

```sql
SELECT DepartmentID, EmployeeID, Name, PerformanceScore, rnk AS Rank
FROM (
    SELECT
        DepartmentID, EmployeeID, Name, PerformanceScore,
        ROW_NUMBER() OVER (
            PARTITION BY DepartmentID
            ORDER BY PerformanceScore DESC
        )   AS rnk
    FROM Employee
) ranked
WHERE rnk <= 2
ORDER BY DepartmentID, rnk;
```

> Use `ROW_NUMBER` (not RANK) when ties should not both qualify; use `DENSE_RANK` when ties should.

---

### Challenge 5 — Month-over-month revenue growth (last 12 months) `[High]`

> **Prompt**: Show monthly revenue for the past 12 months and the percentage growth compared to the previous month.

```sql
WITH Monthly AS (
    SELECT
        YEAR(OrderDate)  AS Yr,
        MONTH(OrderDate) AS Mo,
        SUM(Amount)      AS Revenue
    FROM Orders
    WHERE OrderDate >= DATEADD(MONTH, -12, GETDATE())
    GROUP BY YEAR(OrderDate), MONTH(OrderDate)
)
SELECT
    Yr, Mo,
    FORMAT(DATEFROMPARTS(Yr, Mo, 1), 'yyyy-MM')   AS MonthLabel,
    Revenue,
    LAG(Revenue) OVER (ORDER BY Yr, Mo)            AS PrevMonthRevenue,
    ROUND(
        100.0 * (Revenue - LAG(Revenue) OVER (ORDER BY Yr, Mo))
              / NULLIF(LAG(Revenue) OVER (ORDER BY Yr, Mo), 0),
    2)                                             AS MoMGrowthPct
FROM Monthly
ORDER BY Yr, Mo;
```

---

### Challenge 6 — Consecutive login streaks (gaps and islands) `[Medium]`

> **Prompt**: Find the longest consecutive daily login streak per user.

```sql
WITH DailyLogins AS (
    SELECT UserID, CAST(LoginTime AS DATE) AS LoginDate
    FROM LoginLog
    GROUP BY UserID, CAST(LoginTime AS DATE)
),
Grouped AS (
    SELECT UserID, LoginDate,
           DATEADD(DAY,
               -ROW_NUMBER() OVER (PARTITION BY UserID ORDER BY LoginDate),
               LoginDate
           )   AS GroupKey
    FROM DailyLogins
),
Streaks AS (
    SELECT UserID, GroupKey,
           MIN(LoginDate)  AS StreakStart,
           MAX(LoginDate)  AS StreakEnd,
           COUNT(*)        AS StreakLength
    FROM Grouped
    GROUP BY UserID, GroupKey
)
SELECT UserID, StreakStart, StreakEnd, StreakLength,
       RANK() OVER (PARTITION BY UserID ORDER BY StreakLength DESC) AS StreakRank
FROM Streaks
ORDER BY StreakLength DESC;
```

---

### Challenge 7 — Pivot monthly sales without PIVOT keyword `[Medium]`

> **Prompt**: Transform rows of (ProductID, Month, Sales) into a wide table with one column per month using conditional aggregation.

```sql
SELECT
    ProductID,
    SUM(CASE WHEN Mo = 1  THEN Sales ELSE 0 END)  AS Jan,
    SUM(CASE WHEN Mo = 2  THEN Sales ELSE 0 END)  AS Feb,
    SUM(CASE WHEN Mo = 3  THEN Sales ELSE 0 END)  AS Mar,
    SUM(CASE WHEN Mo = 4  THEN Sales ELSE 0 END)  AS Apr,
    SUM(CASE WHEN Mo = 5  THEN Sales ELSE 0 END)  AS May,
    SUM(CASE WHEN Mo = 6  THEN Sales ELSE 0 END)  AS Jun,
    SUM(CASE WHEN Mo = 7  THEN Sales ELSE 0 END)  AS Jul,
    SUM(CASE WHEN Mo = 8  THEN Sales ELSE 0 END)  AS Aug,
    SUM(CASE WHEN Mo = 9  THEN Sales ELSE 0 END)  AS Sep,
    SUM(CASE WHEN Mo = 10 THEN Sales ELSE 0 END)  AS Oct,
    SUM(CASE WHEN Mo = 11 THEN Sales ELSE 0 END)  AS Nov,
    SUM(CASE WHEN Mo = 12 THEN Sales ELSE 0 END)  AS Dec_Month,
    SUM(Sales)                                     AS YearTotal
FROM (
    SELECT ProductID, MONTH(SaleDate) AS Mo, Amount AS Sales
    FROM MonthlySales
    WHERE YEAR(SaleDate) = YEAR(GETDATE())
) src
GROUP BY ProductID
ORDER BY ProductID;
```

---

### Challenge 8 — Find orders where the same customer ordered 2+ times in one day `[Medium]`

> **Prompt**: Identify customers who placed more than one order on the same calendar day — possible duplicate or high-engagement detection.

```sql
SELECT
    CustomerID,
    CAST(OrderDate AS DATE)  AS OrderDay,
    COUNT(*)                 AS OrderCount,
    SUM(Amount)              AS DailyTotal
FROM Orders
GROUP BY CustomerID, CAST(OrderDate AS DATE)
HAVING COUNT(*) >= 2
ORDER BY OrderCount DESC, DailyTotal DESC;
```

---

### Challenge 9 — Median salary per department `[Medium]`

> **Prompt**: Calculate the median salary for each department. SQL Server has no native MEDIAN function.

```sql
SELECT DepartmentID,
       ROUND(
           AVG(CAST(Salary AS FLOAT)),  -- Median approximation via PERCENTILE
       2) AS ApproxMedian
FROM (
    SELECT DepartmentID, Salary,
           ROW_NUMBER() OVER (PARTITION BY DepartmentID ORDER BY Salary)    AS rn_asc,
           COUNT(*) OVER (PARTITION BY DepartmentID)                         AS total
    FROM Employee
) t
WHERE rn_asc IN (total / 2, total / 2 + 1, (total + 1) / 2)
GROUP BY DepartmentID
ORDER BY DepartmentID;
```

> For SQL Server 2012+: use `PERCENTILE_CONT(0.5) WITHIN GROUP (ORDER BY Salary) OVER (PARTITION BY DepartmentID)`

```sql
SELECT DISTINCT DepartmentID,
       PERCENTILE_CONT(0.5) WITHIN GROUP (ORDER BY Salary)
           OVER (PARTITION BY DepartmentID) AS MedianSalary
FROM Employee
ORDER BY DepartmentID;
```

---

### Challenge 10 — Employees with salary above company average AND above their department average `[High]`

> **Prompt**: Find employees earning more than both the company-wide average salary and their own department's average salary.

```sql
SELECT EmployeeID, Name, DepartmentID, Salary
FROM (
    SELECT *,
           AVG(Salary) OVER ()                          AS CompanyAvg,
           AVG(Salary) OVER (PARTITION BY DepartmentID) AS DeptAvg
    FROM Employee
) t
WHERE Salary > CompanyAvg
  AND Salary > DeptAvg
ORDER BY Salary DESC;
```

---

## Quick Interview Cheat Sheet — Taiwan Company Focus

### Most-tested SQL concepts (by frequency across all Taiwan companies)

| Rank | Concept | Companies That Ask |
|------|---------|-------------------|
| 1 | Window functions (ROW_NUMBER, RANK, LAG, SUM OVER) | All |
| 2 | Aggregation + GROUP BY + HAVING | All |
| 3 | Percentage / ratio calculation with NULLIF | TSMC, Foxconn, Delta |
| 4 | Date functions (DATEADD, DATEDIFF, FORMAT, DATEPART) | All |
| 5 | CTEs (including recursive) | Quanta, Compal, TSMC |
| 6 | Self-join / hierarchy queries | Foxconn, Pegatron |
| 7 | Running totals / moving averages | Foxconn, Delta, Acer |
| 8 | CASE WHEN conditional logic | All |
| 9 | NULL handling (ISNULL, COALESCE, NULLIF) | All |
| 10 | Stored procedure writing | All MIS roles |

### Salary / HR queries (almost always in every company's test)

- Find Nth highest salary
- Employees earning above department average
- Top N per group (DENSE_RANK or ROW_NUMBER)
- Department headcount + budget summary

### Manufacturing-specific concepts (Taiwan-specific)

- Yield rate = PASS / TOTAL × 100
- OEE = Availability × Performance × Quality × 100
- FPY (First-Pass Yield) = PassOnFirstAttempt / TotalInspected × 100
- Defect Rate = Defects / TotalProduced × 100
- On-time delivery % = OnTime / Total × 100
- Inventory Turnover = QuantityConsumed / AvgStockLevel

### Key formulas to memorize for percentage calculations

```sql
-- Always wrap denominator with NULLIF to prevent divide-by-zero
ROUND(100.0 * numerator / NULLIF(denominator, 0), 2) AS PctValue
```

---

*End of Taiwan-Based Company MSSQL Interview Guide*
