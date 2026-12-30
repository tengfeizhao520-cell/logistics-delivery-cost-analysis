# Logistics Delivery Cost Analysis

Power BI cost analysis comparing two delivery models on 11 months of real milk-run delivery data from an anonymized logistics company in China (Jan-Nov 2026, 15,219 waybills, 143,632 pieces).

<img width="1678" height="952" alt="scenario-comparison" src="https://github.com/user-attachments/assets/77fbfd81-d21f-4fe6-b594-dae48f66936e" />
<img width="1672" height="956" alt="overview" src="https://github.com/user-attachments/assets/07785084-bb1a-4006-bd42-469c124305f8" />

## Business Question

The company delivers to small and medium supermarkets on a regional milk-run route. Should it keep using a carrier transfer model at a fixed rate of 120 CNY per cubic metre, or switch to direct delivery with its own rented vehicle and driver?

## Method
 
- Carrier cost: monthly volume x 120 CNY/m3.
- Direct cost: vehicle rent 3,500 CNY/month + running cost 204 CNY per round trip (300 km electricity + highway toll) + driver piece-rate pay.
- Extra trips calculated day by day from daily data: a second vehicle is needed when daily delivery points exceed 30 or daily load exceeds 5 tonnes. - Extra-trip running costs are included in direct cost.
- Three driver piece-rate scenarios tested: 0.8, 0.9, and 1.0 CNY per piece.

## Key Findings
 
- Direct delivery is cheaper in every month, even after extra-trip costs.
- Average monthly savings: about 7,050 CNY at 0.8 CNY/piece, 5,745 CNY at 0.9, and 4,439 CNY at 1.0.
- Average monthly driver pay: about 10,446 CNY at 0.8, 11,752 CNY at 0.9, and 13,057 CNY at 1.0.
- 87 extra trips were needed over 11 months, concentrated in the June-August peak season (56 trips). Most extra trips were triggered by the 5-tonne weight limit, not the stop limit.
- Volume peaks in July at 20,834 pieces, more than double the low season.
## Tools
 
Excel for cost modelling and scenario calculation, Power BI for the dashboard (measures for scenario comparison, daily data for extra-trip analysis).

## Note
 
Company name, route, and customer details are anonymized. Raw data is not included.
