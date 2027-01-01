# Inventory, POS & Supplier Reconciliation System

**Google Sheets | 2026 | Freelance, for a retail business**

> This repository is a demo rebuilt with made-up sample data. It shows the design and logic of the real project; no client or employer data is included.

## The problem
Stock, sales and supplier accounts lived in separate files. Nobody could say how much stock was left of a product, when to reorder, or how much was still owed to each supplier.

## What the system does
- Updates **stock automatically** from supplies received, POS sales and returns to suppliers.
- Shows a **low-stock alert** when a product reaches its minimum, and flags negative stock as a data problem to check.
- Reconciles each **supplier's account**: goods received, returns and payments, giving the outstanding balance.
- The live system also covered partner consignment sales and daily cash; this demo focuses on stock and supplier reconciliation.

## Sheet structure
| Tab | Purpose |
|---|---|
| Supplier_Balance | Outstanding balance per supplier |
| Stock | Current stock and alerts per SKU |
| Products | SKU, brand, size, supplier, cost, price and minimum stock |
| Supplies | Supplier invoices line by line |
| POS_Sales | Sales from the point of sale |
| Supplier_Returns | Goods returned to suppliers |
| Supplier_Payments | Payments made to suppliers |

## Key formulas
```
Received          =SUMIF(Supplies!D:D,A2,Supplies!E:E)
Sold              =SUMIF(POS_Sales!C:C,A2,POS_Sales!D:D)
Current stock     =C2-D2-E2
Alert             =IF(F2<0,"Check data",IF(F2<=G2,"Reorder","OK"))
Supplier balance  =B2-C2-D2
```
The live system used **SUMIF**, **FILTER** and **LAMBDA**. The same logic in Google Sheets looks like this:
```
Products to reorder       =FILTER(Stock!A2:B,Stock!H2:H="Reorder")
Stock per SKU in one go   =BYROW(Stock!A2:A,LAMBDA(sku,IF(sku="",,SUMIF(Supplies!D:D,sku,Supplies!E:E)-SUMIF(POS_Sales!C:C,sku,POS_Sales!D:D))))
```

## Sample file
[`sample/inventory_supplier_sample.xlsx`](sample/inventory_supplier_sample.xlsx): 30 products, 4 suppliers, 60 supply lines, 120 sales.

## Skill this project added
Connecting several flows (purchases, sales, returns and payments) into one system, using SUMIF, FILTER and LAMBDA to keep stock and balances updated without manual work.
