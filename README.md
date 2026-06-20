Dangote Petroleum Refinery - Operations Intelligence Dashboard
Tool: Power BI Desktop

Data Period: May 2023 - June 2026

Dataset: 6 structured tables, 10 DAX measures, 5 report pages

Author: Richard Courage Cobbinah

Project Overview
This dashboard provides a comprehensive operational intelligence analysis of the Dangote Petroleum Refinery, the world's largest single-train refinery at 650,000 barrels per day nameplate capacity, located in Lekki, Lagos, Nigeria.
The analysis covers the full operational lifecycle from official commissioning on May 22, 2023 through to February 2026 when the facility reached 100% nameplate capacity. It tracks three interconnected operational realities: production ramp-up performance, crude feedstock supply failures, and downstream fuel price consequences.

Key Analytical Findings
Production Performance

The refinery took 33 months from commissioning to reach full 650,000 bpd capacity. Commercial production of diesel and aviation fuel began January 12, 2024. Petrol (PMS) production did not commence until September 2024 after stabilisation of the reformer and isomers units. By August 2025 output reached 610,000 bpd (94% utilisation) before achieving full nameplate capacity in February 2026.
The Crude Supply Crisis

The most significant finding in this analysis is the catastrophic feedstock shortfall. Between October 2025 and mid-March 2026, the refinery received only 29.21 million barrels of crude against a requirement of 108.74 million barrels. This represents a supply fulfilment rate of 26.9%, meaning more than 73% of crude needs went unmet.
NNPC, the national oil company, was contractually obligated to supply 350,000 bpd under the Crude-for-Naira deal but consistently delivered as little as 120,000 bpd. Supply halted entirely in February 2025. The average cargo delivery was 5 per month against a requirement of 13 to 15 cargoes.
To compensate, the refinery sourced crude internationally from Brazil, Angola, Equatorial Guinea, Algeria, and the United States, paying premiums of $3 to $18 per barrel above the Brent benchmark.
Fuel Price Consequences

The direct consequence of the feedstock shortfall is visible in the price data. PMS prices climbed from N820/litre at launch in September 2024 to an all-time high of N1,300/litre in April 2026, a 58.5% increase in 19 months. The only significant price relief was December 2025 when prices fell to an all-time low of N699/litre as the refinery temporarily increased domestic supply. The total price spread across the analysis period is N601/litre.
Nigeria Refining Landscape

Dangote holds 66.7% of Nigeria's total operational refining capacity of 974,500 bpd. The remaining 33.3% is fragmented across 8 refineries, 7 of which are government-owned and operating at partial capacity. This concentration means any operational disruption at Dangote directly impacts national fuel supply and pricing.

Dashboard Structure
Page 1: Executive Summary

Command centre layout with 6 KPI cards, combo chart overlaying crude supply against PMS price (showing the inverse relationship), national capacity donut chart, capacity utilisation waterfall, and interactive slicers for year and price direction.
Page 2: Production Ramp-Up Analysis (2023-2026)

Area chart tracking capacity utilisation from 0% to 100%, output volume by product and milestone, full milestone timeline table, and KPI cards for peak capacity and months to full capacity.
Page 3: Crude Supply Gap Analysis

Monthly crude received vs required bar chart, NNPC cargo deliveries vs requirement chart, supply fulfilment rate trend line, and data type filter to distinguish actual from estimated data points.
Page 4: PMS Fuel Price Analysis (2024-2026)

Full price movement line chart, diverging bar chart of price changes by event (negative bars for decreases, positive for increases), detailed price movement table with event annotations, and max/min price cards.
Page 5: Nigeria Refining Landscape

Donut chart of national capacity by refinery, treemap showing capacity share, bar chart by owner type (Private vs Government), and complete refinery status table.

Data Sources
All data compiled from publicly available sources including NMDPRA BIDEC fact sheets, Dangote Refinery press releases, PUNCH Nigeria, BusinessPost Nigeria, Vanguard, and Intelpoint energy analytics. Months where only aggregate block data was available are flagged with an Is_Estimated column for transparency.

Technical Stack
Power BI Desktop, Excel (data preparation), Python/openpyxl (dataset construction and cleaning), DAX (10 custom measures including Total Crude Shortfall, Avg Supply Fulfilment Pct, Price Spread NGN, Total Cargo Gap).

About the Author
Richard Courage Cobbinah is an MSc Applied Business Analytics candidate at Glasgow Caledonian University with 14 years of professional experience in petroleum downstream operations and banking in Ghana. This project combines domain expertise in petroleum sector operations with advanced data analytics and visualisation skills.
Portfolio: github.com/courage-analytics-glitch
