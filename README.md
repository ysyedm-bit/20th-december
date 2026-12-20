# Rysin Motors Business Dashboard

A lightweight, browser-based business dashboard for Rysin Motors. The first version uses HTML, CSS, JavaScript and browser LocalStorage; it does not need Node.js, npm, a backend or a database.

## Open the dashboard
1. Download `index.html`.
2. Open it in Chrome, Edge or another modern browser.
3. Your records are saved in that browser on that device.

## Features
- Executive KPIs for revenue, expenses, gross/net profit, vehicle sales, available stock, customer outstanding and enquiries.
- Sales, inventory, customer, expense and custom-project records with add, edit, delete, search and status/category filters.
- Dynamic charts and management insights.
- Monthly sales and revenue targets.
- CSV exports, CSV import, JSON backup/restore and browser print-to-PDF.
- Light/dark theme.

## Important accounting notes
- Only sales marked **Completed** contribute to recognised sales revenue.
- Revenue is selling price × quantity less discount.
- Enter the unit vehicle cost in each sale's **Unit vehicle cost** field. Cost of goods sold is unit cost × quantity for completed sales only.
- Expenses are deducted from gross profit to calculate net profit.
- Customer payments are tracked separately; they do not increase recognised revenue.
- Outstanding is calculated as sale value less payment received.
- Inventory purchase costs are shown as inventory value and are not automatically added to expenses. Avoid recording the same procurement as an expense as well.
- Results are provisional if vehicle cost or expense data is missing or incomplete.

## Data safety
LocalStorage is specific to the browser profile and device. It is not a shared multi-user database and is not encrypted by this application. Export a JSON backup regularly, especially before clearing browser data or moving devices. Restore replaces the current dashboard data after confirmation.

## CSV import format
Use the exact field keys shown in the application source/schema. For example, Sales columns can be:
`date,customer,model,quantity,price,discount,cost,received,salesperson,status`

Dates should use `YYYY-MM-DD`. Numeric fields should contain plain numbers without currency symbols or thousands separators. CSV import appends records; it does not update existing records.

## Charts and internet access
Chart.js is loaded from jsDelivr. The dashboard's forms, records, calculations and tables work without Chart.js, but charts require an internet connection unless you replace the CDN script with a locally hosted Chart.js file.

## Sample data
Use **Settings → Load sample data** to load clearly labelled demonstration records. This replaces existing records after confirmation. Sample records are not real Rysin Motors business data.
