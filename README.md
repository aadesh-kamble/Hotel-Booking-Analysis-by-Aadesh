# Hotel Booking Analytics

## Project Overview

This project analyzes hotel booking data to understand booking behavior, revenue generation, cancellations, and customer trends. The objective is to identify business opportunities that improve revenue, reduce cancellations, and optimize hotel operations through data-driven insights.

---

## Business Problem

- Understand revenue performance across hotels and countries.
- Analyze booking patterns and seasonality.
- Identify major contributors to hotel cancellations.
- Evaluate customer booking behavior.
- Recommend strategies to improve occupancy and profitability.


---
## Dataset

| Item | Description |
|------|---------|
|Source|Kaggle|
|Records|119,390|
|Hotels|City Hotel & Resort Hotel|



---
## Tools Used

| Tool | Purpose |
|------|---------|
| MySQL | Data Cleaning & Analysis |
| Python | EDA & Statistical Analysis |
| Tableau | Dashboard |
| GitHub | Version Control |

---

## Project Structure

1. Data collection
2. Data cleaning(SQL)
3. Feature Engineering
4. Exploratory Data Analysis (Python)
5. Hypothesis Testing (Python)
6. Dashboard Development (Tableau)
7. Business Insights & Recommendations

---

## Dashboard
### 1. Business Performance Dashboard ###
![Business Performance Dashboard](images/Business_Performance.png)


### 2. Cancellation Risk Analysis Dashboard ###
![Cancellation_Risk_Analysis_Dashboard](images/Cancellation_Risk_Analysis.png)


### 3. Guest Behavior & Operational Insights Dashboard ###
![Guest_Behavious_and_Operations Dashboard](images/Guest_behavious_and_operations.png)

---
[Click to view the Dashboard on Tableau Public](https://public.tableau.com/app/profile/aadesh.kamble/viz/HotelbookingOperationsDash/GuestBehaviorOperationalInsights?publish=yes)
---

## Business Recommendations

1. Implement dynamic pricing during peak demand months (July–August), when both Revenue and ADR reach their highest levels, and introduce promotional offers during lower-demand months such as January, February, November, and December to improve occupancy.
2. Prioritize revenue optimization for **City Hotels**, as they generate approximately **$14.4M** in revenue compared to $11.6M for Resort Hotels. At the same time, focus on reducing the **42% cancellation rate** observed in City Hotels.
3. Strengthen partnerships with the **Online TA** segment, which contributes the highest revenue ($13.7M), while encouraging more direct bookings to reduce dependency on third-party booking platforms and associated commission costs.
4. Review booking policies for the Groups segment, which has the highest cancellation rate (61%). Consider requiring **advance deposits** or stricter cancellation terms to minimize revenue loss.
5. Encourage **Non-Refundable booking** options, as they exhibit the lowest cancellation behavior compared to No Deposit and Refundable bookings. Promote these plans through discounts or exclusive offers.
6. Implement targeted communication for long lead-time bookings, since cancellation rates increase significantly as lead time increases. Automated reminders and flexible modification options may help reduce last-minute cancellations.
7. Develop customer retention initiatives, as New Guests (115,578) significantly outnumber Repeat Guests (3,810). Introducing loyalty programs, personalized offers, and post-stay engagement can improve repeat business.
8. Optimize hotel operations for **short stays**, as Short Stay bookings dominate the dataset. Streamline housekeeping schedules, room turnaround times, and check-in/check-out processes to improve operational efficiency.
9. Focus international marketing efforts on high-performing countries, particularly **Portugal (PRT)**, the United Kingdom (GBR), France (FRA), Spain (ESP), and Germany (DEU), while exploring growth opportunities in lower-contributing markets.
10. Leverage guest preference data to enhance the customer experience. Since most guests submit 0–1 special requests, proactively offering personalized add-on services or upgrades during booking may increase guest satisfaction and ancillary revenue.
