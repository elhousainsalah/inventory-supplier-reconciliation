<p align="center"><img src="assets/banner.svg" alt="Inventory, POS & Supplier Reconciliation System in Google Sheets" width="100%"></p>

<p align="center"><img src="https://img.shields.io/badge/Google%20Sheets-34A853?style=for-the-badge&logo=googlesheets&logoColor=white" alt="Google Sheets"> <img src="https://img.shields.io/badge/2026-13807A?style=for-the-badge" alt="2026"> <img src="https://img.shields.io/badge/Demo%20data-6E7781?style=for-the-badge" alt="Demo data"></p>

# Inventory, POS & Supplier Reconciliation System in Google Sheets

**Google Sheets | 2026 | Freelance, for a retail business**

A linked system that keeps stock up to date from purchases and sales, warns when a product needs reordering, and shows exactly how much is owed to each supplier.

> [!NOTE]
> This is a demo rebuilt with **made-up data**. It shows how the real system was designed and built; no client or employer data is included.

## Contents

[Problem](#the-problem-it-solved) · [Before and after](#before-and-after) · [How it works](#how-it-works) · [Preview](#preview) · [How I built it](#how-i-built-it) · [Key formulas](#key-formulas) · [Try it](#try-the-sample)

## The problem it solved

- Stock, sales and supplier accounts lived in separate files.
- Nobody could say how much of a product was left or when to reorder it.
- Supplier balances had to be worked out by hand from invoices, returns and payments.

## Before and after

| Before | After |
|---|---|
| Stock, sales and supplier accounts in separate files. | Stock always current from purchases, sales and returns. |
| No answer to how much stock is left or when to reorder. | Reorder alerts before a product runs out. |
| Supplier balances worked out by hand. | Each supplier's balance ready at any moment. |

## Results

- **Systems built for 3K+ products and 23 supplier accounts.**

<sub>From my CV: scale of the real system.</sub>

## How it works

```mermaid
flowchart LR
    S0["Products"] --> H["Stock + Supplier_Balance"]
    S1["Supplies"] --> H["Stock + Supplier_Balance"]
    S2["POS_Sales"] --> H["Stock + Supplier_Balance"]
    S3["Supplier_Returns"] --> H["Stock + Supplier_Balance"]
    S4["Supplier_Payments"] --> H["Stock + Supplier_Balance"]
    classDef hub fill:#0B2545,color:#fff,stroke:#13807A
    class H hub
```

| Tab / File | What it holds |
|---|---|
| Supplier_Balance | Goods received, returns, payments and outstanding balance per supplier |
| Stock | Current stock and alert per product |
| Products | SKU, brand, size, supplier, cost, price and minimum stock |
| Supplies | Supplier invoices line by line |
| POS_Sales | Sales from the point of sale |
| Supplier_Returns | Goods returned to suppliers |
| Supplier_Payments | Payments made to suppliers |

## Preview

**Outstanding balance per supplier**

<img src="assets/supplier-balance.png" alt="Outstanding balance per supplier" width="100%">

**Current stock with Reorder and Check data alerts**

<img src="assets/stock.png" alt="Current stock with Reorder and Check data alerts" width="100%">

## How I built it

| Step | What I did | Tools |
|:---:|---|---|
| **1** | Built one product list with SKU, supplier, cost, price and minimum stock | Google Sheets |
| **2** | Logged supplier invoices line by line, with supplier and cost filled in from the SKU | VLOOKUP |
| **3** | Linked POS sales and supplier returns to the same SKUs | Google Sheets |
| **4** | Calculated current stock per product: received - sold - returned | SUMIF |
| **5** | Added alerts: Reorder at the minimum, and Check data when stock goes below zero | IF, conditional formatting |
| **6** | Reconciled each supplier: goods received - returns - payments = outstanding balance | SUMIF |
| **7** | Built lists such as products to reorder that update by themselves | FILTER, LAMBDA |

## Outcome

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

`Google Sheets` · `SUMIF` · `FILTER` · `LAMBDA` · `VLOOKUP` · `Conditional formatting`

## Try the sample

Download [`sample/inventory_supplier_sample.xlsx`](sample/inventory_supplier_sample.xlsx): 30 products, 4 suppliers, 60 supply lines, 120 sales.

## Skill this project added

Connecting purchases, sales, returns and payments into one system that updates itself.

---

<p align="center"><b>Elhousain Salah Moustafa</b> · Operations &amp; Data Analytics · <a href="https://www.linkedin.com/in/elhousain-salah-moustafa">LinkedIn</a> · <a href="https://github.com/elhousainsalah">All projects</a></p>
