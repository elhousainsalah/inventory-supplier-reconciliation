<p align="center"><img src="assets/banner.svg" alt="Inventory, POS & Supplier Reconciliation System in Google Sheets" width="100%"></p>

<p align="center"><img src="https://img.shields.io/badge/Google%20Sheets-34A853?style=for-the-badge&logo=googlesheets&logoColor=white" alt="Google Sheets"> <img src="https://img.shields.io/badge/2026-13807A?style=for-the-badge" alt="2026"> <img src="https://img.shields.io/badge/Demo%20data-6E7781?style=for-the-badge" alt="Demo data"></p>

# Inventory, POS & Supplier Reconciliation System in Google Sheets

**Google Sheets | 2026 | Freelance, for a retail business**

A linked system that keeps stock up to date from purchases and sales, warns when a product needs reordering, and shows exactly how much is owed to each supplier.

> [!NOTE]
> This is a demo rebuilt with **made-up data**. It shows how the real system was designed and built; no client or employer data is included.

### Real project vs this demo

| | Real project | This demo |
|---|---|---|
| Products | 3K+ | 30 |
| Supplier accounts | 24 | 4 |
| Supply invoices | 37 | 60 supply lines |
| Payments to suppliers | 41 | 10 |
| Daily shop shift records | 3 months, one row per day | 120 POS sales |

<sub>Real figures are counts only, from the client's sheets and my CV. No amounts, prices or names are shared.</sub>


### Project details

| | |
|---|---|
| **Role** | Designed and built the linked sheets on my own as a freelance project. The business pays the suppliers; I track what each supplier delivered and was paid, and reconcile the balance |
| **Client** | A perfume retail business with a shop, an online team and 24 supplier accounts |
| **Timeline** | About two weeks of work spread over separate sessions, closed in September 2026 (the date is when the last task was done), with the daily shift sheet running from October 2026 |
| **What it covers** | Stock from POS sales and supplies, supplier invoices, payments and returns, partner consignment sales and daily cash |
| **Quality checks** | Each supplier balance is worked out from invoices, payments and returns, so any gap shows up instead of being hidden in one total |
| **Time saved** | Working out supplier balances and checking the cash went from a full day to about an hour |
| **Used by** | The shop team for daily cash and stock, and the owner for supplier balances |

## Contents

[Problem](#the-problem-it-solved) · [Before and after](#before-and-after) · [How it works](#how-it-works) · [Preview](#preview) · [Walkthrough](#walkthrough-every-tab-in-order) · [How I built it](#how-i-built-it) · [Key formulas](#key-formulas) · [Try it](#try-the-sample)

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

- **Systems built for 3K+ products and 24 supplier accounts.**

<sub>Scale of the real system, from my CV and the client's sheets.</sub>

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
| Products | SKU, brand, size, supplier, cost, price and minimum stock |
| Supplies | Supplier invoices line by line |
| POS_Sales | Sales from the point of sale |
| Supplier_Returns | Goods returned to suppliers |
| Supplier_Payments | Payments made to suppliers |
| Stock | Current stock and alert per product |
| Supplier_Balance | Goods received, returns, payments and outstanding balance per supplier |

## Preview

**Outstanding balance per supplier**

<img src="assets/supplier-balance.png" alt="Outstanding balance per supplier" width="100%">

**Current stock with Reorder and Check data alerts**

<img src="assets/stock.png" alt="Current stock with Reorder and Check data alerts" width="100%">

## Walkthrough: every tab in order

The same order the work is done in. All data is made up.

**1. Products**

The product master: SKU, brand, size, supplier, cost, selling price and minimum stock. Brand and supplier are coloured dropdowns.

<img src="assets/walkthrough/01-products.png" alt="1. Products" width="100%">

**2. Supplies**

Every supplier invoice line: date, invoice number, supplier, SKU, quantity and cost.

<img src="assets/walkthrough/02-supplies.png" alt="2. Supplies" width="100%">

**3. POS sales**

Sales exported from the point-of-sale system, one line per receipt item.

<img src="assets/walkthrough/03-pos-sales.png" alt="3. POS sales" width="100%">

**4. Supplier returns**

Items sent back to suppliers, with their value.

<img src="assets/walkthrough/04-supplier-returns.png" alt="4. Supplier returns" width="100%">

**5. Supplier payments**

Payments to each supplier, with the payment method as a coloured dropdown.

<img src="assets/walkthrough/05-supplier-payments.png" alt="5. Supplier payments" width="100%">

**6. Stock**

Received minus sold minus returned gives current stock. The alert shows OK, Reorder when stock is under the minimum, or Check data when stock goes below zero.

<img src="assets/walkthrough/06-stock.png" alt="6. Stock" width="100%">

**7. Supplier balance**

Goods received, returns and payments per supplier, giving the balance still owed.

<img src="assets/walkthrough/07-supplier-balance.png" alt="7. Supplier balance" width="100%">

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
