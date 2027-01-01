# Inventory, POS & Supplier Reconciliation System in Google Sheets

**Google Sheets | 2026 | Freelance, for a retail business**

A linked system that keeps stock up to date from purchases and sales, warns when a product needs reordering, and shows exactly how much is owed to each supplier.

> **Note:** This is a demo rebuilt with made-up data. It shows how the real system was designed and built; no client or employer data is included.

## The problem it solved

- Stock, sales and supplier accounts lived in separate files.
- Nobody could say how much of a product was left or when to reorder it.
- Supplier balances had to be worked out by hand from invoices, returns and payments.

## What's inside

| Tab / File | What it holds |
|---|---|
| Supplier_Balance | Goods received, returns, payments and outstanding balance per supplier |
| Stock | Current stock and alert per product |
| Products | SKU, brand, size, supplier, cost, price and minimum stock |
| Supplies | Supplier invoices line by line |
| POS_Sales | Sales from the point of sale |
| Supplier_Returns | Goods returned to suppliers |
| Supplier_Payments | Payments made to suppliers |

## How I built it

| Step | What I did | Tools |
|---|---|---|
| 1 | Built one product list with SKU, supplier, cost, price and minimum stock | Google Sheets |
| 2 | Logged supplier invoices line by line, with supplier and cost filled in from the SKU | VLOOKUP |
| 3 | Linked POS sales and supplier returns to the same SKUs | Google Sheets |
| 4 | Calculated current stock per product: received - sold - returned | SUMIF |
| 5 | Added alerts: Reorder at the minimum, and Check data when stock goes below zero | IF, conditional formatting |
| 6 | Reconciled each supplier: goods received - returns - payments = outstanding balance | SUMIF |
| 7 | Built lists such as products to reorder that update by themselves | FILTER, LAMBDA |

## Result

- Stock for every product is always current.
- Products to reorder show up before they run out.
- Each supplier's balance is ready at any moment, with every invoice and payment behind it.

## Key formulas

```
Received          =SUMIF(Supplies!D:D,A2,Supplies!E:E)
Current stock     =C2-D2-E2
Alert             =IF(F2<0,"Check data",IF(F2<=G2,"Reorder","OK"))
Products to reorder (Google Sheets)  =FILTER(Stock!A2:B,Stock!H2:H="Reorder")
```

The live system also covered partner consignment sales and daily cash; this demo focuses on stock and supplier reconciliation.

## Tools used

Google Sheets, SUMIF, FILTER, LAMBDA, VLOOKUP, Conditional formatting

## Try the sample

Download [`sample/inventory_supplier_sample.xlsx`](sample/inventory_supplier_sample.xlsx): 30 products, 4 suppliers, 60 supply lines, 120 sales.

## Skill this project added

Connecting purchases, sales, returns and payments into one system that updates itself.
