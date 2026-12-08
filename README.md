# CarryBee Ops Control Tower

Interactive operations report for CarryBee Express, built from the Power BI report (5 pages) as a single HTML page.

**Live:** https://carrybee-ops-control-tower.vercel.app

![Executive Overview](preview.jpg)

## Pages
1. **Executive Overview** – KPI cards, auto summary, daily operations pulse, final status mix, Hive Health Map, city health table
2. **City Performance** – volume and SLA-breach by city, risk quadrant, pickup × delivery lane matrix, worst lanes
3. **Rider Performance** – top 3 riders per city (Q4), rider map, rider scorecard and watch-list (Q5)
4. **SLA Root Cause** – stage lead times, impact of holds, City Change reasons (Q6), delivery attempts, aging
5. **AI Early-Warning** – SLA-breach model (logistic regression, AUC 0.96), what-if simulator, calibration, early-warning list

## How to use
- Slicers at the top (date, pickup city, delivery city, final status, SLA type) apply to every page.
- Click a hexagon, bar, donut slice or table row to cross-filter the page; click again or press **Clear** to remove it.
- Click a table header to sort. Hover a visual and use ⤢ for focus mode. **Export** downloads this page or all 5 pages as PDF, or this page as a PNG image.
- Open a page directly: `index.html#page=1` … `#page=5`.

## Data
700 closed consignments (2 Mar – 21 Apr 2026) from orders, order logs, customers and delivery men. Customer names are not included.
Everything runs in the browser; the only external file is the ECharts library from cdnjs.
