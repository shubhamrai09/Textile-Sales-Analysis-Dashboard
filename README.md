# Textile Sales Analysis Dashboard

An interactive, single-file sales analytics dashboard for a textile / yarn trading business. It turns years of raw invoice data (item, brand, customer, city, quantity in kg, month) into answers a sales team can act on, without a database, a server, or any BI licence. Open one HTML file in a browser and it works.

---

## The problems this dashboard solves

| Business problem | How the dashboard answers it |
|---|---|
| **"Are we growing or shrinking?"** Sales figures sit in ledgers and nobody can see the trend across years. | **By Year** view: total sales for any April–March financial year, year-on-year % change, and a month-by-month bar chart. |
| **"Why does business drop after Diwali?"** Seasonality is felt but never measured. | **Sales Comparison** splits every year into Apr–Oct (7 months) vs Nov–Mar (5 months), compares average sales per month, and shows the after-October change for every year side by side. |
| **"Is this month good or bad compared with the same month in earlier years?"** | **By Month** view: pick a month and see it for every year, plus a full *All Months × All Years* heat-map table with totals and averages. Part months are flagged so they don't distort averages. |
| **"Which item or brand is actually selling?"** | Instant search across every item and brand (e.g. a yarn count or a brand name). All charts, totals and tables re-filter to that selection. |
| **"Who bought this product, and who stopped buying it?"** | **By Customer** view: pick a product → see how many customers bought it each year → see each customer's year-wise sales, last purchase, and the other items they buy. Sort by highest, lowest, name, or latest buyer. |
| **"What does this one customer buy from us?"** Sales reps walk into meetings without history. | **Customer Items by Year**: a sheet of every item a customer bought, year by year in kg, downloadable as a PDF to carry into the meeting. |
| **"Give me the phone numbers of everyone in Surat who buys this yarn."** Building call / WhatsApp lists by hand takes hours. | **Mobile Numbers** view: filter by one or more cities and/or an item, then export a CSV (with or without company names, optional 91 prefix) or send the list to a Google Sheet / WhatsApp campaign tool. |
| **"We need to post samples / price lists to 200 customers."** Writing addresses by hand. | **Stickers** view: generates a print-ready PDF of address labels (2 × 8 on a 21.3 × 30.3 cm sheet), filtered by city, item or customer, with optional mobile numbers and a start-label offset for part-used sheets. |
| **"Send me a report I can print."** | **Download PDF report**: a printable sales report by state, city and customer for the selected item. |

---

## Features at a glance

- **Six views:** By Year · By Month · By Customer · Customer Items by Year · Mobile Numbers · Stickers
- **Indian number formats:** Thousands (K), full kg, or Lakh / Crore
- **Financial-year aware:** April–March years, with the running year handled as a part year
- **Exports:** PDF reports, customer sheets as PDF, CSV contact lists, label PDFs (generated in the browser with [pdf-lib](https://pdf-lib.js.org/))
- **Light and dark mode**, keyboard shortcuts (`/` to search), mobile-friendly layout
- **Zero backend:** everything runs client-side from one HTML file

## Tech

- Plain HTML, CSS and vanilla JavaScript (no framework, no build step)
- Hand-drawn SVG charts (bar charts, donut, heat-map table)
- `pdf-lib` for PDF generation
- Data is embedded in the page as compact JSON arrays: `[item, brand, [monthly kg …]]` and customer records

## Run it

```bash
git clone https://github.com/shubhamrai09/Textile-Sales-Analysis-Dashboard.git
cd Textile-Sales-Analysis-Dashboard
# open index.html in any modern browser
```

## Data privacy

The dashboard was built on real company sales data. The version in this public repository uses **sample / anonymised data only**: customer names, mobile numbers and addresses are not real. To use it with your own data, replace the data block inside `index.html` with your own export in the same format.

## Who this is for

Owners and sales managers of textile, yarn, fabric or any B2B distribution business who sell to hundreds of repeat customers across many cities and want to see trends, seasonality, customer behaviour and contact lists in one place.
