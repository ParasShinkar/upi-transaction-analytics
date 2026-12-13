# UPI Transaction Analytics (Power BI + Tableau)

The same UPI-style payments dataset analysed twice: once as an interactive Power BI report and once as a Tableau workbook. The project compares how the two tools handle filtering, grouping and charts on the same data.

> **Synthetic data:** this dataset is generated, not real payment data. The evidence is listed under Data below. The project demonstrates tool skills and does not describe real UPI behaviour.
>
> **Course context:** <!-- Edit: say whether this was built following a course, and what you did yourself. -->

## Business question
How do transaction volume, amount and success rate vary by city, bank, payment method, device and customer age group?

## Data (`data/upi_transactions.xlsx`)
- **Size:** 20,000 transactions, 20 columns, 1 Jan to 30 Dec 2024. Transaction IDs are unique, with no missing values or duplicates.
- **Columns:** TransactionID, TransactionDate, Amount, BankNameSent, BankNameReceived, RemainingBalance, City, Gender, TransactionType, Status, TransactionTime, DeviceType, PaymentMethod, MerchantName, Purpose, CustomerAge, PaymentMode, Currency, CustomerAccountNumber, MerchantAccountNumber.
- **Why it looks synthetic:**
  - Categories are split almost perfectly evenly: 5,000 transactions each for four cities, four banks and four currencies; exactly 10,000 each for gender, transfer vs payment, and instant vs scheduled; 4,000 for each of five purposes; about 1,667 transactions per month.
  - Amounts are spread evenly between 0 and 2,000.
  - Account numbers run in sequence (for example 123456789013, 123456789014).
  - **Currency is tied to city:** Mumbai is all INR, Delhi all USD, Hyderabad all GBP and Bangalore all EUR. Real UPI transactions are in INR only.
- **Source and licence:** <!-- Add the source link and check the terms before making the repo public. -->

## Power BI report (`power-bi/upi_transaction_dashboard.pbix`)
- **Page 1:** column and line charts of transaction amount, with slicers for purpose, receiving and sending bank, city, transaction type, payment method, merchant, age group, gender and device type, plus a bookmark navigator.
- **Page 2:** a detail table of amount, remaining balance, city and currency, with the same slicers.
- A custom `Age Groups` column is used for filtering.

## Tableau workbook (`tableau/upi_transaction_dashboard.twbx`)
Three worksheets: `Card Visual`, `Column Chart` and `Map Visual`, with no combined dashboard. It uses a calculated field, `Age Groups`: age up to 25 is Age Group 1, up to 35 is Age Group 2, and above 35 is Age Group 3. The packaged workbook contains an embedded data extract.

## Figures computed from the Excel file
| Metric | Value |
|---|---|
| Transactions | 20,000 |
| Successful / failed | 16,000 (80%) / 4,000 (20%) |
| Average amount | 993.6 (range 0 to 1,999.9) |
| Customer ages | 20 to 59 |

**Amounts across currencies cannot be added.** The Amount column mixes USD, EUR, GBP and INR with no conversion, so a grand total of all amounts has no meaning. Compare amounts within one currency, or convert them first.

## Limitations
- Synthetic, perfectly balanced data means differences between cities, banks or devices are artefacts and should not be interpreted.
- The Power BI report is mostly slicers, with two charts and one table, so it is light on visuals.
- I could not confirm that the Tableau extract holds exactly the same data as this Excel file. Check this before calling the two reports directly comparable.
- The Tableau workbook was built from a local file path on the author's computer, so it will not reconnect to the Excel file on another machine without re-pointing the data source.

## Repository structure
```
data/       upi_transactions.xlsx
power-bi/   Power BI report (.pbix)
tableau/    Tableau workbook (.twbx)
```

## Author
Paras Shinkar
