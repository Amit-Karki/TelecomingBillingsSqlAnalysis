# Telecom Billing, Revenue Risk & Churn Analysis

**What can a telecom company learn from its billing data about customer payments, revenue risks, and customer churn?**

## Introduction

For this project, I worked with a telecom dataset from Kaggle containing around 500,000 subscribers and their monthly billing and usage records from July 2025 to May 2026.

The main purpose was to understand customer payment behaviour, identify potential revenue risks, and investigate which factors are associated with customer churn.

I cleaned and prepared the data before loading it into PostgreSQL. I then used SQL to perform the analysis and Power BI to create visualizations for presenting the findings.

**Dataset:** [Telecom 500K Subscribers with Usage Logs – Kaggle](https://www.kaggle.com/datasets/sergionefedov/telecom-500k-subscribers-with-usage-logs)

**Tools Used:** PostgreSQL, DBeaver, Microsoft Excel, Power BI, VS Code

**SQL Skills Used:** CTEs, Window Functions (`LAG`), `FILTER`, `BOOL_OR`, `PERCENTILE_CONT`, Multi-table Joins, Customer-level Aggregation.

---

## Key Findings

- Around 14.15% of the bills were not paid on time. Failed and unpaid bills alone represent approximately 4.8% of total bills but account for around $11 million in monetary value.
- Extra charges from data overage and international roaming do not show a clear relationship with bad payments. The bad payment rate remains around 14% across different charge categories.
- Customers who had a bad payment in the previous month were more likely to have another bad payment (17.82%) compared to those who previously paid on time (13.55%).
- Customers with escalated support tickets had the highest churn rate, around 42.57%, compared to 25.69% among customers without escalated tickets.
- Heavy data users are mostly concentrated in expensive plans, particularly Business (37.62%) and Premium (30.92%).

---

## Database Tables

The analysis uses five tables:

| Table | Description |
|---|---|
| [billing.csv](https://drive.google.com/file/d/1mIDRmPqZLYjvcyuS32BkQTObJpbSpIEC/view?usp=sharing) | Monthly bills, charges, and payment status |
| [support_tickets.csv](https://drive.google.com/file/d/13RbDkz5y6JJMJ9jp1EAMttax6gzQJ9Gh/view?usp=sharing) | Support tickets, issue types, and escalation status |
| [subscriber.csv](https://drive.google.com/file/d/1jagUZgF9_okRTMf5x6pZ3o7edse2I_yH/view?usp=sharing) | Subscriber profiles, plan types, and monthly charges |
| [churn_labels.csv](https://drive.google.com/file/d/1dcsV8-PYyK8QGFrfg1O6qMN1Eop8EUfJ/view?usp=drive_link) | Subscriber churn status, date, and reason |
| [usage_logs.csv](https://drive.google.com/file/d/1xy2O7oEPRRCyTnBTJYfqwYEdgnSmwlva/view?usp=sharing) | Monthly data, voice, SMS, and roaming usage |

**Table Relationships:**

- `subscriber_id` is the primary key in the subscriber table and connects the other tables.
- `billing` and `usage_logs` are connected using a composite key consisting of `subscriber_id` and `year_month`.

---

## Key Definitions

- **Good Payment:** A bill that is paid on time.
- **Bad Payment:** A bill that is not paid on time. It includes paid late, failed, and unpaid bills.
- **Escalated Ticket:** A support issue that cannot be resolved by the initial support employee and is passed to a higher-level employee.
- **Extra Charges:** The combined amount of `data_overage_usd` and `intl_roaming_usd`. Non-zero extra charges are divided into Low, Mid, and High categories using the 33rd and 66th percentiles.
- **Heavy User:** A subscriber whose average monthly data usage is at least twice the overall average data usage.
- **Subscriber Type:** Based on lifetime value (LTV) after tax. High Value is above average LTV, Mid Value is between the median and average, and Low Value is at or below the median.

---

# Analysis

## Query 0: Subscriber Type Analysis

**SQL File:** [query_00_Subscribertype.sql](SqlScripts/query_00_Subscribertype.sql)

**Business Question:**

What is the share of Low, Mid, and High Value subscribers in the total subscriber count?

**Visualization:**

![Subscriber Type Analysis](https://github.com/user-attachments/assets/573c2afb-286c-43da-8b96-ad6acdd62002)

**Query Result:**

![Query 0 Result](imagestable/query_00_table.png)

**Finding:**

Low Value subscribers hold the largest share of the customer base, accounting for 50% of all subscribers. High Value customers account for 40.20%, while Mid Value customers represent only 9.79%.

**Recommendation:**

Since Low Value customers make up half of the subscriber base, the company can focus on increasing their revenue contribution through affordable data and calling packages.

High Value customers should be retained through good service quality, while Mid Value customers can be targeted with suitable mid-range plans.

---

## Query 1: Payment Status and Financial Exposure

**SQL File:** [query_01_bad_payment_size.sql](SqlScripts/query_01_bad_payment_size.sql)

**Business Question:**

How are the bills divided by payment status, and what is the share and monetary value of each category?

**Visualization:**

![Payment Status Analysis](https://github.com/user-attachments/assets/f72d6abc-b35b-47ef-aeec-4bb9f862fffc)

**Query Result:**

![Query 1 Result](imagestable/query_01_table.png)

**Finding:**

Most bills are paid on time (85.85%). Paid Late accounts for 9.38%, Failed payments for 2.96%, and Unpaid bills for 1.82%.

Although failed and unpaid bills represent only around 4.8% of total bills, their combined monetary value is approximately $11 million.

**Recommendation:**

The company should give more attention to failed and unpaid bills because they represent a significant amount of potential revenue that has not been collected.

Regular payment reminders, follow-ups, and suitable recovery measures can help reduce this exposure.

Paid Late bills also need attention because delayed collections can affect the company's cash flow and the money available for regular operations.

---

## Query 2: Extra Charges vs. Bad Payments

**SQL File:** [query_02_extra_charges_vs_bad_payment.sql](SqlScripts/query_02_extra_charges_vs_bad_payment.sql)

**Business Question:**

Do bills with extra charges (Low, Mid, and High) have a higher bad payment percentage compared to bills without extra charges?

**Visualization:**

![Extra Charges vs Bad Payments](https://github.com/user-attachments/assets/c44c7406-0613-4a93-a1e0-a7466856a2a8)

**Query Result:**

![Query 2 Result](imagestable/query_02_table.png)

**Finding:**

The bad payment percentage remains around 14% across all categories, including customers with no extra charges and those with Low, Mid, or High extra charges.

Based on this analysis, higher extra charges do not appear to have a meaningful relationship with bad payment rates.

**Recommendation:**

The company should not focus payment reminders only on customers with high roaming or data overage charges.

Instead, payment history may be a more useful factor when identifying customers who are likely to pay late or fail to pay. This is further explored in the next analysis.

---

## Query 3: Previous Month Payment Behaviour

**SQL File:** [query_03_previous_month_bad_payment.sql](SqlScripts/query_03_previous_month_bad_payment.sql)

**Business Question:**

Does a good or bad payment in the previous month affect the bad payment rate of the next bill?

**Visualization:**

![Previous Month Payment Analysis](https://github.com/user-attachments/assets/7c68964e-36b7-43bd-a625-b3417fbcab3f)

**Query Result:**

![Query 3 Result](imagestable/query_03_table.png)

**Finding:**

Customers who had a good payment in the previous month had a bad payment rate of 13.55%.

However, customers who had a bad payment in the previous month had a higher bad payment rate of 17.82%.

This means customers with a previous bad payment were around 1.3 times more likely to have another bad payment.

**Recommendation:**

The company can use previous payment history to identify customers who may need additional attention.

For example, customers who failed to pay on time in the previous month can receive payment reminders before their next due date.

If a customer repeatedly makes bad payments, the company can review their payment history and consider suitable recovery measures.

*Note: Each subscriber's first bill was excluded because there was no previous month available for comparison.*

---

## Query 4: Bad Payment vs. Customer Churn

**SQL File:** [query_04_bad_payment_vs_churn.sql](SqlScripts/query_04_bad_payment_vs_churn.sql)

**Business Question:**

Do subscribers with at least one bad payment during the data period have a higher churn rate than subscribers who always paid on time?

**Visualization:**

![Bad Payment vs Churn](https://github.com/user-attachments/assets/e4a6ab72-1406-4af3-ac91-a13e918ebaa9)

**Query Result:**

![Query 4 Result](imagestable/query_04_table.png)

**Finding:**

Subscribers with at least one bad payment had a churn rate of 24.52%, compared to 20.08% among subscribers who always paid on time.

This indicates that customers with a history of bad payments had a higher churn rate, approximately 1.2 times that of customers who always paid on time.

**Recommendation:**

The company should investigate why customers with bad payment histories are more likely to leave.

One possible reason could be frequent payment reminders or other customer service issues, although this analysis does not establish the actual cause.

The company can further examine customer payment history and service interactions to understand this relationship.

---

## Query 5: Escalated Support Tickets vs. Customer Churn

**SQL File:** [query_05_escalated_ticket_vs_churn.sql](SqlScripts/query_05_escalated_ticket_vs_churn.sql)

**Business Question:**

Do subscribers with at least one escalated support ticket have a higher churn rate than subscribers without escalated tickets?

*Note: This analysis only includes subscribers who contacted the support team.*

**Visualization:**

![Escalated Tickets vs Churn](https://github.com/user-attachments/assets/31eb3a7a-3fd7-400e-900c-7cca4b18a9b4)

**Query Result:**

![Query 5 Result](imagestable/query_05_table.png)

**Finding:**

Subscribers with at least one escalated support ticket had a churn rate of 42.57%, compared to 25.69% among subscribers without escalated tickets.

This is approximately 1.6 times higher and represents the strongest churn relationship identified in this analysis.

**Recommendation:**

The company should pay closer attention to customers whose support issues are escalated.

Possible reasons include unresolved problems or delays in resolving customer complaints.

The company can investigate resolution time, issue type, and customer satisfaction to understand why these customers are leaving.

Priority follow-ups for escalated cases may also help improve customer retention.

---

## Query 6: Heavy Users by Plan Type

**SQL File:** [query_06_heavy_users_by_plan.sql](SqlScripts/query_06_heavy_users_by_plan.sql)

**Business Question:**

Does the subscription plan type affect the percentage of heavy data users?

**Visualization:**

![Heavy Users by Plan Type](https://github.com/user-attachments/assets/3c1c4b09-cbff-466b-8019-ec8bfc242f67)

**Query Result:**

![Query 6 Result](imagestable/query_06_table.png)

**Finding:**

The percentage of heavy users varies significantly across subscription plans.

Business has the highest heavy user percentage at 37.62%, followed by Postpaid Premium at 30.92% and Postpaid Standard at 12.92%.

Postpaid Basic has almost no heavy users (0.0024%), while Prepaid has 0%.

This shows that heavy data users are mostly concentrated in higher-priced subscription plans.

**Recommendation:**

Postpaid Standard has around 19,389 heavy users, making this group a potential target for Premium plan upgrade offers.

The company can also review data usage patterns in Basic and Prepaid plans before offering upgrades, rather than targeting all customers with the same promotions.

*Note: In my first version, I calculated the heavy user threshold separately for each plan. This resulted in nearly the same percentage of heavy users across plans and did not show the actual differences. Using one common average data usage threshold across all plans provided a more meaningful comparison.*

---

## Overall Summary

| Analysis | Main Result | Business Recommendation |
|---|---|---|
| Subscriber Type | 50% Low Value, 40.20% High Value, 9.79% Mid Value | Focus on increasing revenue from Low Value customers |
| Payment Status | 14.15% bad payments; approximately $11M in Failed and Unpaid bills | Focus on recovering unpaid and failed bills |
| Extra Charges | Around 14% bad payment rate across all categories | Use payment history instead of extra charges to identify payment risks |
| Previous Month Payment | 17.82% vs. 13.55% | Follow up with customers who previously paid badly |
| Bad Payment vs. Churn | 24.52% vs. 20.08% churn rate | Investigate the relationship between payment problems and churn |
| Escalated Tickets vs. Churn | 42.57% vs. 25.69% churn rate | Give priority to customers with escalated support issues |
| Heavy Users by Plan | Business 37.62%, Premium 30.92% | Target Standard heavy users for potential plan upgrades |

---

## Project Limitations

- The dataset covers July 2025 to May 2026, but February 2026 is missing. This limits some time-based comparisons.
- The findings show relationships between different factors, not necessarily cause-and-effect relationships.
- For example, customers with escalated support tickets have higher churn, but this does not prove that ticket escalation directly causes customers to leave.
- The dataset is artificial, so the findings may not fully represent the behaviour of customers in a real telecom company.

## Next Steps

- Develop a customer churn risk score using payment history, escalated tickets, and changes in usage.
- Investigate whether customer usage drops before they leave the company.
- Expand the Power BI visualizations into a more complete interactive dashboard.

---

## Repository Structure

```text
Telecom-Billing-Churn-Analysis/
│
├── README.md
│
├── DDL&dataload/
│
└── SqlScripts/
    ├── query_00_Subscribertype.sql
    ├── query_01_bad_payment_size.sql
    ├── query_02_extra_charges_vs_bad_payment.sql
    ├── query_03_previous_month_bad_payment.sql
    ├── query_04_bad_payment_vs_churn.sql
    ├── query_05_escalated_ticket_vs_churn.sql
    └── query_06_heavy_users_by_plan.sql
```

---

## Author

**Amit Karki**

- [LinkedIn](https://www.linkedin.com/in/amit-karki-2447063bb/)
- [GitHub](https://github.com/Amit-Karki)
- [Email](mailto:amitkarki113@gmail.com)
