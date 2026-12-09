# PhonePe Pulse Data Visualization and Exploration

An interactive Power BI geo dashboard built on PhonePe Pulse data (Q1 2018 to Q4 2022). It covers transactions, registered users and device brands across Indian states and districts.

## Dashboard

![Dashboard](Screenshots/dashboard.png)

## Insights Page

![Insights](Screenshots/insights.png)

## Features

- Geo maps of India by state and by district
- 10 dropdowns: Year, Quarter, State, District, Transaction Type, Device Brand, Metric, Growth Type, Trend Metric and Top N
- KPI cards: total transactions, total amount, registered users, average ticket size and year-on-year growth
- Top 10 states and top 10 districts charts
- Quarterly growth trend, transaction-type mix and device brand share
- Compound annual growth rate (CAGR 2019 to 2022): about 117%

## Key Findings

- **Growth:** In Q4 2022 compared with Q4 2021, transaction value grew about 63%, volume about 82% and registered users about 24%.
- **Payment mix:** Recharge and bill payments fell from about 37% of transactions in 2018 to about 9% in 2022. Merchant payments (46%) and peer-to-peer transfers (41%) now dominate.
- **Top states:** Telangana, Maharashtra and Karnataka make up about 38% of 2022 transaction value.
- **Fastest growth in 2022:** Meghalaya (+163%), Andaman & Nicobar (+146%) and Assam (+120%), from small bases.
- **Ticket size:** The average transaction rose only from about ₹1,278 to ₹1,572, so growth comes from many more small payments.
- **Devices:** Xiaomi, Vivo and Samsung lead (data till Q1 2022).

## Project Structure

PhonePe-Pulse-Dashboard/
├── README.md
├── Phonepay.pbix
├── data/
└── Screenshots/

## Data

The `data/` folder holds the cleaned PhonePe Pulse files: state names standardised, date columns added, and derived metrics such as average ticket size, transactions per user and YoY growth.

## Data Limitations

- Device brand data is available only until Q1 2022.
- Registered users are quarter-end snapshots and should not be summed across quarters.
- Telangana's per-user figures look unusually high, probably because of how users are attributed to states.
- 2018 is a ramp-up year, so growth is measured from 2019.

## How to Open

1. Download `Phonepay.pbix`.
2. Open it with Power BI Desktop (free).

## Tools Used

Power BI Desktop, DAX, Python (pandas) for data cleaning

## Author

japneet kour
