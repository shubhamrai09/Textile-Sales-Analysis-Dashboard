# 🧵 Textile Sales Analysis Dashboard

**Year-wise, month-wise and customer-level sales intelligence for a textile & yarn business: built from raw sales records. No backend. No database. One HTML file.**

![HTML5](https://img.shields.io/badge/HTML5-Structure-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-Styling-1572B6?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6%2B-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![SVG Charts](https://img.shields.io/badge/SVG-Custom%20Charts-FFB13B?style=flat-square&logo=svg&logoColor=black)
![pdf-lib](https://img.shields.io/badge/pdf--lib-PDF%20Export-D62828?style=flat-square)
![Status](https://img.shields.io/badge/Status-Completed-2EA44F?style=flat-square)

---

## 📌 Table of Contents

- [Overview](#-overview)
- [Project Demo](#️-project-demo)
- [About the Dataset](#️-about-the-dataset)
- [Project Workflow](#-project-workflow)
- [Key Features](#-key-features)
- [Business Problem](#-business-problem)
- [Project Objectives](#-project-objectives)
- [Tools & Technologies](#️-tools--technologies)
- [How to Use](#-how-to-use)
- [Business Impact](#-business-impact)
- [Future Enhancements](#-future-enhancements)
- [Author](#-author)

---

## 🧭 Overview

A yarn and textile trading business sells hundreds of items to hundreds of repeat customers across many cities. The sales data exists, but it sits in invoice registers, and the questions the owner and sales team actually ask (*are we growing, why does business drop after October, who bought this yarn last year and stopped, who should we call in Surat this week*) can't be answered without hours of filtering.

Before this dashboard, every sales report (yearly totals, month comparisons, customer lists, call lists, address labels) was **built from scratch in Excel, again and again**, each time someone asked. This dashboard replaces that repeated manual work: the report is built once, and every future question is answered in a few clicks.

It turns multi-year sales records (item, brand, customer, city and quantity in kg, month by month) into an interactive, single-file web application. Any item, brand or customer can be found, compared across years and exported as a PDF report, a CSV contact list or a sheet of printed address labels in seconds, with no setup beyond opening a file in a browser.

---

## 🖼️ Project Demo

![Textile Sales Analysis Dashboard demo](media/demo.gif)

▶️ **[Watch the full demo video (MP4)](media/demo.mp4)**

> *The walkthrough covers By Year, By Month, item search, By Customer, Customer Items by Year, Mobile Numbers and Stickers. Customer names, mobile numbers and addresses are pixelated for privacy.*

---

## 🗂️ About the Dataset

- **Source:** company sales register (invoice-level sales of yarn and textile items)
- **Coverage:** financial year **2019–20 (April 2019) onward**, up to the latest available invoice; the running year is treated as a part year
- **Granularity:** monthly sales quantity in **kg** per item, brand and customer, with customer city, state, mobile number and address
- **Financial year:** April to March, matching Indian accounting practice
- **Privacy:** this public repository uses **sample data**. Customer names, mobile numbers and addresses are not real. Item-level structure and formats match the original.

---

## 🔁 Project Workflow

1. Sales records are exported from the accounting / billing system.
2. The export is converted into compact arrays (`[item, brand, [monthly kg …]]` plus customer records) and embedded directly into the page.
3. On load, the data is aggregated in the browser into year, month, item, brand, customer and city summaries.
4. Each view (By Year, By Month, By Customer, Customer Items, Mobile Numbers, Stickers) renders straight from those aggregates, with no server round-trip and no API call.
5. Reports, contact lists and labels are generated in the browser and downloaded as PDF / CSV.

---

## ✨ Key Features

- 📅 **By Year:** total sales for any April–March year, year-on-year growth %, and a month-by-month bar chart
- 🍂 **Seasonality analysis:** Apr–Oct (7 months) vs Nov–Mar (5 months) average sales per month, with the after-October change for every year side by side
- 🗓️ **By Month:** one month across every year, plus an *All Months × All Years* heat-map table with totals and averages (part months flagged, not averaged)
- 🔍 **Smart item & brand search** with live suggestions; every chart and table re-filters to the selection
- 👥 **By Customer:** pick a product → see how many customers bought it each year → see each customer's year-wise sales, last purchase and other items bought
- 📄 **Customer Items by Year:** a full sheet of everything one customer bought, year by year in kg, downloadable as PDF
- 📱 **Mobile Numbers:** filter by city and/or item and export a CSV (with or without company names, optional 91 prefix), or send it to Google Sheets
- 🏷️ **Address Stickers:** print-ready PDF labels (2 × 8 on a 21.3 × 30.3 cm sheet), filtered by city, item or customer, with a start-label offset for part-used sheets
- 🧾 **PDF sales report** by state, city and customer for any selected item
- 🔢 **Indian number formats:** Thousands (K), full kg, or Lakh / Crore
- 🌗 **Light & dark mode**, keyboard shortcut (`/` to search), mobile-friendly layout
- ⚡ **Zero setup:** one self-contained HTML file, dataset included

---

## 🧩 Business Problem

Billing and accounting software records every sale but answers almost no sales questions. To find *which customers bought this yarn last year but not this year*, *whether this November is weaker than the last five Novembers*, or *the phone numbers of every buyer in one city*, someone has to export registers, filter them by hand and rebuild the same pivot tables every time.

**The same report gets rebuilt from scratch every time.** A monthly sales review, a customer's purchase history, a city-wise call list or a set of address labels: each one means exporting the register again, cleaning it again, building the pivot again and formatting it again. The work is repetitive, slow and error-prone, and it eats hours that the sales team should spend selling.

That doesn't scale. It also hides the insights that matter most: the seasonal dip after October, customers who have quietly stopped buying, and products whose customer base is shrinking. Day-to-day tasks like building a call list or writing 200 address labels for samples take hours of manual work.

---

## 🎯 Project Objectives

- **Stop rebuilding reports from scratch**: build once, reuse for every question
- **Cut the time and manual effort** behind every sales report, list and label
- Make **sales growth and seasonality** visible at a glance, for every year
- Make **"who bought this product"** an instant lookup, not an Excel exercise
- Give sales reps a **one-page customer history** to carry into every meeting
- Turn filtered customer lists directly into **call lists, CSVs and printed address labels**
- Replace static sales registers with an always-navigable, filterable view

---

## 🛠️ Tools & Technologies

| Category | Technology |
|---|---|
| Structure | HTML5 |
| Styling | CSS3 (custom properties, light/dark themes, no framework) |
| Logic | Vanilla JavaScript (ES6+) |
| Charts | Hand-built SVG (bar charts, donut, heat-map table) |
| PDF Export | [pdf-lib](https://pdf-lib.js.org/) (embedded) |
| Typography | Google Fonts: Manrope |
| Architecture | Single static HTML file: no backend, no database, no build step |

---

## 🚀 How to Use

1. Download or clone the repository.
2. Open the HTML file directly in any modern browser:
```bash
   open sales_dashboard.html        # macOS
   start sales_dashboard.html       # Windows
   xdg-open sales_dashboard.html    # Linux
```
3. Use the tabs at the top: **By Year, By Month, By Customer, Customer Items by Year, Mobile Numbers, Stickers**.
4. Type in the search bar (or press `/`) to filter by any item or brand; use the customer box to focus on one customer.
5. Pick a sales year (April–March) or a month to compare across years.
6. Use **Download PDF report**, the CSV buttons or **Download sticker PDF** to export.

---

## 📈 Business Impact

- **No more making the same report from scratch:** yearly, monthly, customer-wise and item-wise reports are ready in clicks, instead of being re-exported, re-filtered and re-formatted in Excel every time.
- **Less time, less manual effort:** work that took hours of copying, filtering and formatting (reports, call lists, address labels) now takes minutes, with fewer copy-paste errors.
- **Faster sales review:** year-on-year and month-on-month performance is visible instantly instead of being rebuilt in Excel every month.
- **Seasonality made measurable:** the post-October slowdown is quantified every year, helping plan stock, production and collection cycles.
- **Customer retention signals:** customers who bought a product in earlier years but not this year are easy to spot and follow up.
- **Better-prepared sales meetings:** reps open a customer's full item-by-year history (or carry it as a PDF) before every visit.
- **Targeted outreach in minutes:** city- and product-wise contact lists export straight to CSV or Google Sheets for calls and WhatsApp campaigns.
- **Hours saved on dispatch work:** address labels for samples and price lists print directly from the filtered customer list.
- **Less dependency on one person's memory:** "who buys this item" and "what does this customer buy" can be answered by anyone in the team.
- **Reusable, not one-off:** refreshing the dashboard with a new sales export is a data swap, not a rebuild.

*(No specific time-saved or revenue figures are claimed; these haven't been formally measured.)*

---

## 🔮 Future Enhancements

- 🔄 Automated data refresh from new sales-register exports
- 💰 Sales value (₹) and rate analysis alongside quantity (kg)
- 🚨 Automatic "lost customer" and "declining item" alerts
- 🔮 Demand forecasting per item and season
- 🗄️ Backend + database layer for larger datasets and multi-user access
- 🔐 Role-based access control (hide contact details from non-sales users)

---

## 👤 Author

**Shubham Rai**

---

<div align="center">
<sub>Built to turn raw sales registers into sales decisions, not just reports.</sub>
</div>
