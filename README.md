# Marketplace settlement → balanced journal reference (AU)

A public-domain (CC0) reference for turning online marketplace **settlement reports** into **cent-balanced accounting journals** with Australian GST/BAS treatment. It covers:

- Amazon Seller Central **Flat File V2** settlement report (TSV/CSV)
- eBay Seller Hub **Transaction report** CSV
- Etsy **Monthly statement** CSV
- WooCommerce (WooPayments) / generic marketplace settlement CSV
- Xero **Manual Journal**, MYOB **General Journal**, QuickBooks Online **Journal** import layouts
- AU GST / BAS label mapping (G1, G2, 1A, G11, 1B, LVIG / marketplace-withheld GST)

Live, browser-only implementation: **[SettleDrop](https://settledrop.crispsuite.com)**. Drop in a report and you get the reconciliation, journal and BAS summary described here. Your file never leaves your browser.

> General information only, not tax advice. Column names drift over time and differ between marketplaces and regions; check against your own downloads. Confirm GST treatment with a registered tax or BAS agent.

---

## 1. The reconciliation identity

Every money line in a settlement report falls into exactly one category. Using **signed integer cents** (positive adds to the deposit, negative reduces it):

```
  Gross Sales
+ Shipping & gift-wrap income
+ Promotions            (negative: rebates and discounts)
− Marketplace fees      (commission, final value, transaction, processing, listing, subscription)
− FBA / fulfilment      (FBA per-unit, storage, inbound, shipping labels, postage)
− Advertising           (Sponsored Products, Promoted Listings, Etsy Ads)
− Refunds               (refunded principal + shipping; fee credits go back to fees)
− Reserves              (held negative, released positive)
± Marketplace GST/tax   (collected from buyer and remitted by the marketplace: nets to 0)
± Other adjustments     (reimbursements, liquidations, unexplained row differences)
= Bank deposit          variance = stated deposit − computed  →  must be 0.00
```

Rules that keep the variance exact:

1. **Never use floats.** Parse `"-A$1,234.56"` straight to `-123456` cents (strip currency symbols/codes and thousands separators, handle `(1.00)`, trailing `-`, `--` = empty).
2. **Sum every row**, including rows you don't recognise (they go to *Other*). Dropping a row is the most common cause of a variance.
3. **Use the deposit the report states** (Amazon `total-amount`, eBay `Payout` rows, Etsy `Deposit` rows, Woo `deposit`/`payout` rows). Only derive it when the report doesn't state one, and say so.
4. When a row has a **Net** column, cross-check the split columns against it; post any difference to *Other* and warn rather than silently dropping it.

---

## 2. Amazon Seller Central Flat File V2 settlement

Download: Seller Central → Payments → All statements → *Download Flat File V2*. Tab-separated `.txt`. Sample: [`samples/amazon-v2-settlement-sample.tsv`](samples/amazon-v2-settlement-sample.tsv)

| Column | Use |
|---|---|
| `settlement-id` | Journal reference |
| `settlement-start-date`, `settlement-end-date` | Period (summary row) |
| `deposit-date` | Journal date (summary row) |
| `total-amount` | **Bank deposit** (summary row only) |
| `currency` | Currency |
| `transaction-type` | `Order`, `Refund`, `ServiceFee`, `other-transaction`, `Chargeback Refund`, … |
| `order-id` | Groups lines per order (for withheld-tax detection) |
| `marketplace-name` | `Amazon.com.au` → AU domestic; other marketplaces → GST-free overseas |
| `amount-type` | `ItemPrice`, `ItemFees`, `Promotion`, `ItemWithheldTax`, `other-transaction`, `Cost of Advertising`, … |
| `amount-description` | `Principal`, `Shipping`, `Tax`, `Commission`, `FBAPerUnitFulfillmentFee`, `Storage Fee`, `Current Reserve Amount`, … |
| `amount` | Signed amount |
| `posted-date` | Line date |

The **first data row is the summary row**: `settlement-id`, dates, `total-amount` and `currency` are filled; `transaction-type`/`amount-type` are blank. `total-amount` equals the sum of the `amount` column.

| `amount-type` / `amount-description` | Category | AU tax |
|---|---|---|
| `ItemPrice` / `Principal` | Sales (Refund type → Refunds) | GST on Income (AU) / GST Free (overseas) |
| `ItemPrice` / `Shipping`, `GiftWrap` | Shipping | follows the sale |
| `ItemPrice` / `Tax`, `ShippingTax` on an order with withheld tax | Marketplace GST (pass-through) | BAS Excluded |
| `ItemWithheldTax` / `MarketplaceFacilitatorTax-*`, `LowValueGoodsTax-*` | Marketplace GST (pass-through) | BAS Excluded |
| `Promotion` / * | Promotions | follows the sale |
| `ItemFees` / `Commission`, `RefundCommission`, `VariableClosingFee`, `FixedClosingFee` | Marketplace fees | GST on Expenses |
| `ItemFees` / `FBA*`, `ShippingChargeback`, `GiftwrapChargeback` | Fulfilment | GST on Expenses |
| `Cost of Advertising` | Advertising | GST on Expenses |
| `Storage Fee`, `Inbound Transportation Fee`, removal/disposal | Fulfilment | GST on Expenses |
| `Subscription Fee` | Marketplace fees | GST on Expenses |
| `Current Reserve Amount` / `Previous Reserve Amount Balance` | Reserves | BAS Excluded |
| Reimbursements, liquidations, anything else | Other | BAS Excluded |

## 3. eBay Seller Hub Transaction report

Download: Seller Hub → Payments → Reports → *Transaction report* → CSV. The file starts with a few preamble lines; find the header row by looking for `Type` + `Net amount`. Sample: [`samples/ebay-transactions-sample.csv`](samples/ebay-transactions-sample.csv)

| Column | Use |
|---|---|
| `Transaction creation date` | Line date |
| `Type` | `Order`, `Refund`, `Claim`, `Payment dispute`, `Other fee`, `Shipping label`, `Hold`, `Payout`, … |
| `Order number` | Reference |
| `Ship to country` | AU → domestic; other → GST-free export |
| `Net amount` | What the row adds to the eBay balance (per-row cross-check) |
| `Payout date`, `Payout ID` | Deposit date and journal reference (from `Payout` rows) |
| `Item subtotal`, `Shipping and handling`, `Seller collected tax` | Sales / shipping |
| `eBay collected tax` | Pass-through (collected and remitted by eBay) |
| `Final Value Fee - fixed`, `Final Value Fee - variable`, `Regulatory operating fee`, `International fee`, other `* fee` columns | Marketplace fees |
| `Description` | Classifies `Other fee` rows (`Promoted Listings…` → Advertising) |

`Order`: sales = subtotal + seller-collected tax; shipping = S&H; fees = −Σ|fee columns|; `eBay collected tax` posted as +tax/−tax (nets to 0). `Refund`/`Claim`: refunds = −(subtotal + S&H + tax); fee credits = +Σ|fee columns|. **Bank deposit** = Σ|`Net amount`| of `Payout` rows.

## 4. Etsy Monthly statement

Download: Shop Manager → Finances → Monthly statements → *Download CSV*. Sample: [`samples/etsy-statement-sample.csv`](samples/etsy-statement-sample.csv)

| Column | Notes |
|---|---|
| `Date` | e.g. `November 2, 2026` |
| `Type` | `Sale`, `Fee`, `Tax`, `Marketing`, `Shipping`, `Refund`, `Deposit`, … |
| `Title`, `Info` | Description; `Order #…` reference; deposit amount appears in the title (`A$287.49 sent to your bank account`) |
| `Currency` | |
| `Amount`, `Fees & Taxes`, `Net` | `A$45.00`, `-A$2.93`, `--` for empty |

| `Type` | Category |
|---|---|
| `Sale` | Sales = Amount; Fees & Taxes → fees |
| `Fee` (transaction, processing, listing, regulatory) | Marketplace fees |
| `Tax` whose title mentions a fee (`GST: Transaction fee`) | Marketplace fees (GST on fees, 1B) |
| `Tax` otherwise (buyer tax collected/remitted by Etsy) | Marketplace GST (pass-through) |
| `Marketing` (Etsy Ads, Offsite Ads) | Advertising |
| `Shipping` (postage labels) | Fulfilment |
| `Refund` | Refunds = −|Amount|; Fees & Taxes (credit) → fees |
| `Deposit` | **Bank deposit** (amount parsed from Title) |

Etsy deposits run on a schedule, so a month can carry an undeposited opening/closing balance. That shows as a real, non-zero variance.

## 5. WooCommerce / generic settlement CSV

WooPayments → Transactions → Download. Any marketplace CSV with these (case-insensitive) headers also works:

| Purpose | Accepted headers |
|---|---|
| Date | `Date / Time (UTC)`, `Date`, `Created`, `Transaction date` |
| Type | `Type`, `Transaction type` (`charge`/`sale`/`order`, `refund`/`dispute`, `payout`/`deposit`, `fee`, `reserve`, …) |
| Gross | `Amount`, `Gross`, `Total` (incl. shipping & GST) |
| Shipping (optional, included in gross) | `Shipping` |
| Fees | `Fees`, `Fee`, `Commission` |
| Net (cross-check) | `Net`, `Net amount` |
| Country | `Customer Country`, `Country` (AU/blank → domestic) |
| Deposit | `Deposit ID`, `Payout ID`, `Deposit Date` |

No `Type` column: positive = sale, negative = refund. No payout rows: deposit is derived.

---

## 6. Journal layout (one balanced journal per settlement)

One line per *(category, tax rate)*, plus a clearing line equal to the computed deposit. Positive signed amounts are **credits**, negative are **debits**, so debits = credits by construction.

| Account (default code) | Typical side | Tax rate (Xero) | MYOB | QBO AU |
|---|---|---|---|---|
| Marketplace Clearing / bank (615) | Dr deposit | BAS Excluded | N-T | Out of Scope |
| Marketplace Sales (200), AU | Cr | GST on Income | GST | GST |
| Marketplace Sales (200), overseas | Cr | GST Free Income | EXP | GST free |
| Shipping Income (210) | Cr | follows sale | | |
| Promotions & Discounts (215) | Dr | follows sale | | |
| Sales Refunds (220) | Dr | follows sale | | |
| Marketplace Fees (404) | Dr | GST on Expenses | GST | GST |
| Fulfilment & Postage (425) | Dr | GST on Expenses | GST | GST |
| Advertising (400) | Dr | GST on Expenses | GST | GST |
| Marketplace Reserve Held (625) | Dr held / Cr released | BAS Excluded | N-T | Out of Scope |
| Marketplace GST Clearing (826) | nets to 0 | BAS Excluded | N-T | Out of Scope |
| Marketplace Adjustments (260) | either | BAS Excluded | N-T | Out of Scope |

If the settlement is negative (fees exceed sales) the clearing line is a **credit**.

### Xero Manual Journal CSV

```
*Narration,*Date,Description,*AccountCode,*TaxRate,*Amount,TrackingName1,TrackingOption1
```
`*Amount`: positive = debit, negative = credit; each journal (same narration + date) sums to `0.00`. Dates `dd/mm/yyyy`. Imported journals arrive as drafts; check the "Amounts are" setting before posting. Example output for the Amazon sample: [`samples/xero-manual-journal-output.csv`](samples/xero-manual-journal-output.csv)

### MYOB General Journal (TXT, tab-delimited; CSV also accepted)

```
Journal Number  Date  Memo  Inclusive  Account Number  Debit Amount  Credit Amount  Tax Code  GST Amount  Allocation Memo
```
One blank line between journals. `Inclusive` = `X` on GST lines. Tax codes `GST`, `EXP`, `FRE`, `N-T`. MYOB account numbers look like `4-1100`; remap before import.

### QuickBooks Online Journal CSV

```
JournalNo,JournalDate,AccountName,Debits,Credits,Description,TaxCode,TaxAmount
```
Rows with the same `JournalNo` form one entry; Σ Debits = Σ Credits. Account **names** must match your QBO chart.

---

## 7. AU GST / BAS rules used

| Label | Calculation |
|---|---|
| **G1** total sales | AU domestic sales (GST-inclusive, net of promos & refunds) + GST-free exports |
| **G2** export sales | Sales on overseas marketplaces / shipped overseas |
| **1A** GST on sales | Σ 1/11 × each GST-inclusive domestic line (credit +, debit −), rounded half away from zero per line |
| **G11** non-capital purchases | Marketplace fees + fulfilment + ads incl. GST (when charged GST) |
| **1B** GST on purchases | Σ 1/11 × each GST-inclusive fee line |
| LVIG / marketplace-withheld | Domestic sales where the marketplace collected and remitted the GST (Marketplace Facilitator / low value imported goods). Reported separately and **excluded from G1**; the withheld tax is pass-through (BAS Excluded) |
| Net GST | 1A − 1B (positive = payable) |

Assumptions to check with your BAS agent: marketplace fees charged to an ABN/GST-registered AU seller include GST (switch off if not); Etsy statements don't show buyer location, so Etsy sales default to domestic.

---

## 8. Samples

| File | Contents |
|---|---|
| `samples/amazon-v2-settlement-sample.tsv` | Amazon AU V2 settlement: AU + one Amazon.com order with facilitator tax, promos, refund, FBA, storage, ads, subscription, reserve, reimbursement. Deposit A$298.94 |
| `samples/ebay-transactions-sample.csv` | eBay AU transaction report with preamble: AU + US orders, refund, Promoted Listings, shipping label, payout. Deposit A$1,407.43 |
| `samples/etsy-statement-sample.csv` | Etsy monthly statement: sales, transaction/processing/listing fees, GST on fees, Etsy Ads, label, refund, deposit. Deposit A$287.49 |
| `samples/woocommerce-settlement-sample.csv` | WooPayments transactions: AU + NZ charges, refund, dispute with fee, deposit. Deposit A$907.69 |
| `samples/xero-manual-journal-output.csv` | Xero Manual Journal produced from the Amazon sample (sums to 0.00, deposit line A$298.94) |

All sample data is fictional. Every sample reconciles to a **$0.00 variance**. Try them in one click at **[settledrop.crispsuite.com](https://settledrop.crispsuite.com)**.

## License

[CC0 1.0 Universal](LICENSE): no rights reserved. Copy, adapt and use without attribution.

Amazon, eBay, Etsy, WooCommerce, Xero, MYOB and QuickBooks are trademarks of their respective owners. This reference is not affiliated with or endorsed by them.
