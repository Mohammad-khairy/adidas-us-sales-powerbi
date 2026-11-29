<div align="center">
  <img src="header.svg" alt="Adidas US Sales - Power BI Dashboard" width="100%"/>
</div>

# Adidas US Sales - Power BI Dashboard

An interactive Power BI report analyzing Adidas retail sales performance in the US market: what sells, where it sells, and through which retailers and channels. Built to give a sales leadership view of $900M in sales across products, regions, and partners.

## At a glance

<div align="center">
  <img src="insights.svg" alt="Headline metrics and chart" width="100%"/>
</div>


## Demo Video

https://github.com/Mohammad-khairy/adidas-us-sales-powerbi/assets/demo.mp4

The full walkthrough is also attached at [`demo.mp4`](demo.mp4).

## The dashboard in motion

<div align="center">
  <img src="demo.gif" alt="Animated dashboard walkthrough" width="100%"/>
</div>

*Animated preview of the live dashboard - the full tour is in [demo.mp4](demo.mp4).*

## Page 1 - Executive Overview

![Executive Overview](page-1-executive-overview.jpg)

The landing page answers "how are we doing?" at a glance.

- **KPI cards**: Total sales **$900M**, Total COGS **$568M**, Total profit **$332M**, Total units sold **2.48M**.
- **Slicers**: filter the whole report by **Retailer** and **Region** (Midwest, Northeast, South, Southeast, West).
- **Total sales by month**: a seasonal line from January ($71M) to December ($86M), peaking in **July at $95M** with a second peak in August ($92M) and a March low of $57M.
- **Total sales by region**: the **West region leads at $270M**, followed by Northeast ($186M), Southeast ($163M), South ($145M) and Midwest ($136M).
- **Operating profit by retailer**: West Gear ($86M), Foot Locker ($81M), Sports Direct ($74M), Kohl's ($37M), Amazon ($29M) and Walmart ($26M).

## Page 2 - Product & Market Analysis

![Product and Market Analysis](page-2-product-market.jpg)

Which products drive the business, and where demand sits geographically.

- **Top products in sales**: Men's Street Footwear leads at **$208.8M**, then Women's Apparel ($179.0M), Men's Athletic Footwear ($153.7M), Women's Street Footwear ($128.0M), Men's Apparel ($123.7M) and Women's Athletic Footwear ($106.6M).
- **Operating margin per product**: the same ranking holds for margin, from $83M (Men's Street Footwear) down to $39M (Women's Athletic Footwear).
- **Price per unit vs units sold**: a combo chart comparing unit price and volume per product category. Women's Apparel pairs the highest volume with a mid-range price; Men's Street Footwear leads revenue on strong volume at $71K units.
- **Total sales by state and city**: a filled map showing how sales are distributed across the US, highlighting the strongest state and city markets.

## Page 3 - Sales Strategy & Channels

![Sales Strategy and Channels](page-3-sales-strategy.jpg)

Where to push next: channels and retail partners.

- **Sales & profit distribution by sales method**: **In-store leads with $127.6M (38.4%)**, ahead of Outlet ($108.0M, 32.5%) and Online ($96.6M, 29.1%).
- **Total sales & operating profit by retailer partner**: West Gear is the biggest partner ($243M sales / $86M profit), then Foot Locker ($220M / $81M), Sports Direct ($182M / $74M), Kohl's ($102M / $37M), Amazon ($78M / $29M) and Walmart ($75M / $26M).
- **Sales momentum & channel performance**: monthly trend lines comparing how each sales method performs across the year, showing the July peak concentrated in in-store and outlet channels.

## Tools & Techniques

- **Power BI** report design: multi-page layout with a consistent dark/gold theme and navigation
- **DAX** measures for KPIs, margins and channel shares
- **Power Query** for data cleaning and shaping before modeling
- **Combo charts, filled maps, pie and bar charts**, synchronized slicers across pages
- **Data modeling** across retailer, product, region, date and sales-method dimensions

---

Built by **Mohammad Khairy** - Data Analyst & BI Developer. Part of my [portfolio](https://mohammad-khairy.github.io/portfolio/).
