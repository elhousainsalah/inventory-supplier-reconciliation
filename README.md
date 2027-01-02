<p align="center"><img src="assets/banner.svg" alt="Inventory, POS & Supplier Reconciliation System in Google Sheets" width="100%"></p>

<p align="center"><img src="https://img.shields.io/badge/Google%20Sheets-34A853?style=for-the-badge&logo=googlesheets&logoColor=white" alt="Google Sheets"> <img src="https://img.shields.io/badge/2026-13807A?style=for-the-badge" alt="2026"> <img src="https://img.shields.io/badge/Demo%20data-6E7781?style=for-the-badge" alt="Demo data"></p>

# Inventory, POS & Supplier Reconciliation System in Google Sheets

**Google Sheets | 2026 | Freelance, for a retail business**

A linked system that keeps stock up to date from purchases and sales, warns when a product needs reordering, and shows exactly how much is owed to each supplier.

> [!NOTE]
> This is a demo rebuilt with **made-up data**. It shows how the real system was designed and built; no client or employer data is included.

> [!TIP]
> **Live dashboards:** [Sample dashboard](https://elhousainsalah.github.io/p/inventory/) · [Try it yourself](https://elhousainsalah.github.io/p/inventory/try.html) · [Google Sheet](https://docs.google.com/spreadsheets/d/1mbPioJqo7wtDONq6HN9UkipLaubRoXEDuT3Wxg5EPCM/edit?usp=sharing) · [Make your own copy](https://docs.google.com/spreadsheets/d/1mbPioJqo7wtDONq6HN9UkipLaubRoXEDuT3Wxg5EPCM/copy)

### Real project vs this demo

| | Real project | This demo |
|---|---|---|
| Products | 3K+ | 50 |
| Supplier accounts | 24 | 10 |
| Supply invoices | 37 | 100 supply lines |
| Payments to suppliers | 41 | 20 |
| Daily shop shift records | 3 months, one row per day | 100 POS sales |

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

[Problem](#the-problem) · [Questions](#questions-this-project-answers) · [Answers](#how-each-question-is-answered) · [Results](#results) · [How it works](#how-it-works) · [Preview](#preview) · [Walkthrough](#walkthrough-every-tab-in-order) · [How I built it](#how-i-built-it) · [All formulas](#all-formulas) · [Try it](#try-it-yourself) · [Data](#data) · [Limits](#limits) · [What I learned](#what-i-learned)

## The problem

A perfume retailer with 3K+ products and 24 supplier accounts kept stock, shop sales and supplier accounts in separate files. Nobody could say how much of a product was left or when to reorder it, and working out what was owed to each supplier took a full day by hand.

## Questions this project answers

1. How much of each product is in stock right now?
2. Which products need to be reordered before they run out?
3. What did each supplier deliver, what was sent back, and what was paid?
4. How much does the business owe each supplier, and does any supplier owe the business?
5. How can the owner trust the balance without redoing it by hand?

## How each question is answered

### 1. How much of each product is in stock right now?

Current stock is worked out for every SKU as received from suppliers - sold at the point of sale - returned to suppliers, so it updates the moment a new line is added.

- **This demo:** 50 products from 10 brands, fed by 100 supply lines, 100 POS sales and 10 returns.
- **Where in the sheet:** `Stock`

### 2. Which products need to be reordered before they run out?

Each product has a minimum stock level. The alert shows Reorder when stock falls under it, and Check data if stock ever goes below zero.

- **This demo:** 23 of 50 products flagged for reorder, 27 OK.
- **Where in the sheet:** `Stock` · `Products`

### 3. What did each supplier deliver, what was sent back, and what was paid?

Supplier invoices, returns and payments each sit in their own list with the supplier as a dropdown, so every figure can be traced to a line.

- **This demo:** 928,500 received from 10 suppliers, 9,950 returned and 690,000 paid in 20 payments.
- **Where in the sheet:** `Supplies` · `Supplier_Returns` · `Supplier_Payments`

### 4. How much does the business owe each supplier, and does any supplier owe the business?

Balance = goods received - returns - payments for each supplier, with a status of We owe supplier or Supplier owes us.

- **This demo:** 228,550 still owed in total; 7 suppliers are owed money and 3 owe the business.
- **Where in the sheet:** `Supplier_Balance`

### 5. How can the owner trust the balance without redoing it by hand?

Nothing is typed into the balance: every number is a formula over the invoice, payment and return lines, so any gap shows up instead of hiding in one total.

- **Real project:** working out supplier balances and checking the cash went from a full day to about an hour.
- **Where in the sheet:** `Supplier_Balance`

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

## All formulas

Every formula in the sheet, in tab order. The same list is in the sheet's `Formulas` tab.

| # | Tab | Column | Header | Formula | What it does |
|:---:|---|:---:|---|---|---|
| 1 | Supplies | C | Supplier | `=VLOOKUP(D2,Products!$A:$E,5,FALSE)` | Brings the product's supplier from Products by SKU. |
| 2 | Supplies | F | Unit Cost | `=VLOOKUP(D2,Products!$A:$F,6,FALSE)` | Brings the product's unit cost. |
| 3 | Supplies | G | Line Total | `=E2*F2` | Quantity x unit cost. |
| 4 | POS_Sales | E | Unit Price | `=VLOOKUP(C2,Products!$A:$G,7,FALSE)` | Brings the product's selling price. |
| 5 | POS_Sales | F | Line Total | `=D2*E2` | Quantity x unit price. |
| 6 | Supplier_Returns | B | Supplier | `=VLOOKUP(C2,Products!$A:$E,5,FALSE)` | Brings the supplier of the returned product. |
| 7 | Supplier_Returns | E | Value | `=D2*VLOOKUP(C2,Products!$A:$F,6,FALSE)` | Returned quantity x unit cost. |
| 8 | Stock | B | Product | `=VLOOKUP(A2,Products!$A:$B,2,FALSE)` | Brings the product name by SKU. |
| 9 | Stock | C | Received | `=SUMIF(Supplies!D:D,A2,Supplies!E:E)` | Adds every quantity received from suppliers. |
| 10 | Stock | D | Sold (POS) | `=SUMIF(POS_Sales!C:C,A2,POS_Sales!D:D)` | Adds every quantity sold at the point of sale. |
| 11 | Stock | E | Returned to Supplier | `=SUMIF(Supplier_Returns!C:C,A2,Supplier_Returns!D:D)` | Adds every quantity sent back to suppliers. |
| 12 | Stock | F | Current Stock | `=C2-D2-E2` | Received - sold - returned. |
| 13 | Stock | G | Min Stock | `=VLOOKUP(A2,Products!$A:$H,8,FALSE)` | Brings the minimum stock level from Products. |
| 14 | Stock | H | Alert | `=IF(F2<0,"Check data",IF(F2<=G2,"Reorder","OK"))` | Check data if stock is below zero, Reorder at or under the minimum, otherwise OK. |
| 15 | Supplier_Balance | B | Goods Received | `=SUMIF(Supplies!C:C,A2,Supplies!G:G)` | Adds the value of everything received from the supplier. |
| 16 | Supplier_Balance | C | Returns | `=SUMIF(Supplier_Returns!B:B,A2,Supplier_Returns!E:E)` | Adds the value of everything sent back to the supplier. |
| 17 | Supplier_Balance | D | Payments | `=SUMIF(Supplier_Payments!B:B,A2,Supplier_Payments!C:C)` | Adds every payment made to the supplier. |
| 18 | Supplier_Balance | E | Outstanding Balance | `=B2-C2-D2` | Goods received - returns - payments. |
| 19 | Supplier_Balance | F | Status | `=IF(E2>0,"We owe supplier",IF(E2<0,"Supplier owes us","Settled"))` | We owe supplier, Supplier owes us or Settled, from the balance sign. |
| 20 | Supplier_Balance | Totals row | Totals | `=SUM(B2:B11)` | Total for each column across all suppliers. |

## Tools used

`Google Sheets` · `SUMIF` · `FILTER` · `LAMBDA` · `VLOOKUP` · `Conditional formatting`

## Try it yourself

| | Link |
|---|---|
| Sample dashboard, with filters | [Open](https://elhousainsalah.github.io/p/inventory/) |
| Try it yourself: change the rules or edit the data and everything recalculates | [Open](https://elhousainsalah.github.io/p/inventory/try.html) |
| The Google Sheet, view only | [Open](https://docs.google.com/spreadsheets/d/1mbPioJqo7wtDONq6HN9UkipLaubRoXEDuT3Wxg5EPCM/edit?usp=sharing) |
| Your own editable copy of the sheet | [Make a copy](https://docs.google.com/spreadsheets/d/1mbPioJqo7wtDONq6HN9UkipLaubRoXEDuT3Wxg5EPCM/copy) |
| The sample as an Excel file | [Download](https://github.com/elhousainsalah/inventory-supplier-reconciliation/raw/main/sample/inventory_supplier_sample.xlsx) |

## Data

All data in this project is **made up for the demo**. No client or employer data is included.

| Tab | What it holds |
|---|---|
| `Products` | 50 products with a minimum stock level |
| `Supplies` | 100 supply lines, Jul to Aug 2026 |
| `POS_Sales` | 100 receipts from the shop system, Aug to Sep 2026 |
| `Supplier_Returns` | 10 returns to suppliers, Sep 2026 |
| `Supplier_Payments` | 20 payments, Aug to Sep 2026 |
| `Stock` | Stock on hand for the 50 products |
| `Supplier_Balance` | What is owed to each of 10 suppliers, with a total |

## Limits

- Stock is only as right as the supplies, returns and sales entered. A supply that was never entered shows as a stock gap.
- Supplier balances cover supplies, returns and payments in the sheet. A discount agreed outside the sheet has to be entered by hand.
- It tracks one shop. Several branches would need a branch column on every tab.

## Keywords

`inventory management` · `stock control` · `reorder point` · `supplier reconciliation` · `accounts payable` · `POS sales` · `retail operations` · `vendor balance` · `Google Sheets` · `Excel`

## What I learned

Connecting purchases, sales, returns and payments into one system that updates itself.

---

<p align="center"><b>Elhousain Salah Moustafa</b> · Operations &amp; Data Analytics · <a href="https://www.linkedin.com/in/elhousain-salah-moustafa">LinkedIn</a> · <a href="https://github.com/elhousainsalah">All projects</a></p>
