# 📊 Meta Ads Performance Dashboard

An interactive Power BI dashboard analyzing Meta (Facebook/Instagram) ad campaign 
performance — covering reach, engagement, conversions, and budget utilization across 
campaigns, ad types, audiences, and geographies.

## 📈 Project Overview

Built on a simulated Meta Ads dataset 
<img width="1267" height="723" alt="Image" src="https://github.com/user-attachments/assets/9501d3eb-71c8-44ec-ae30-c10161c6c2e1" />


## 🛠️ Tools & Technologies
- **Power BI** — dashboard build & data modeling
- **DAX** — custom measures for CTR, engagement rate, conversion rate, purchase rate, ROAS
- **Star schema**: `ad_events` (fact) joined to `ads`, `campaigns`, `users` (dimensions)

## 📌 Key KPIs (live dashboard figures)
| Metric | Value |
|---|---|
| Impressions | 124K |
| Clicks | 15K |
| Engagements | 21.4K |
| Purchases (Conversions) | 708 |
| CTR | 11.9% |
| Engagement Rate | 17.2% |
| Conversion Rate | 4.8% |
| Purchase Rate | 0.6% |
| Total Budget | $2.54M |
| Avg Budget / Campaign | $50.72K |

## 📊 Dashboard Features
- KPI summary cards across the top
- Donut chart — engagement by gender
- Bar chart — engagement by age
- Weekly (stacked) and hourly (area) engagement trend charts
- Geo map — engagement by country
- Calendar heat map — daily engagement patterns
- Ad-type performance table (Carousel / Stories / Image / Video)
- Dynamic measure selector + campaign/interest filters

## 💡 Insights
- Video ads post the lowest impression volume (4K) but stay competitive on CTR (11.6%) — 
  worth testing at higher spend to see if it scales.
- Image ads have the highest engagement rate (17.6%) among all formats.
- Female audience share (37%) is highest engagement segment, followed by "All"-targeted 
  ads (37%) and Male (26%).
- Purchase rate (0.6%) is well below conversion rate (4.8%) from clicks — most of the 
  drop-off happens between impression and click, not click and purchase, which points to 
  creative/targeting refinement rather than landing-page issues.

*(Swap in your own read of the country map / weekly trend once you've looked at those 
panels closely — I gave you a starting structure, but you'll write these more credibly 
than me since you're looking at the live filters.)*

## 📥 Getting Started
1. Clone or download this repo
2. Open `meta_ads_dashboard.pbix` in Power BI Desktop
3. Refresh data (point to the CSVs in `/data` if prompted)

## 🙌 Acknowledgements
This project was developed for educational and portfolio purposes using a publicly available Meta Ads sample dataset. The dashboard demonstrates Power BI, Power Query, DAX, data modeling, and marketing analytics techniques, and does not represent actual business data.

**Thankyou**
[Akhilesh Pratap Singh]
