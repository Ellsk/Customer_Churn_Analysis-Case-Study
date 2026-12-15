# Customer Churn Analysis: Databel Telecom

**Why do customers leave, and what can the company do about it?**

An Excel case study of 6,687 telecom customers. About **27% of them left**. This analysis finds who leaves, when, and why, and recommends where to act first.

![Overview dashboard](images/overview-dashboard.png)

---

## Summary

- **26.9% of customers churned** (1,796 of 6,687).
- **88% of churned customers were on month-to-month contracts.** Month-to-month customers churn at 46.3%, against 11.3% on one-year and 2.8% on two-year contracts.
- **Customer service calls are the clearest warning sign.** Customers who called 3 or more times churned at about 96%, against 9% for those who never called.
- **Competitors took the most customers.** About 45% of churned customers left because a competitor had a better offer, better devices, more data or faster speeds.
- **Seniors and customers who pay by direct debit or paper cheque churn most.**

**Recommended first move:** move month-to-month customers onto longer contracts, and give any customer who calls support twice a proactive follow-up before they call a third time.

---

## The Business Problem

A telecom company is losing about one in four customers. Winning a new customer costs more than keeping an existing one, so the business wants to know:

1. Which customers are most likely to leave?
2. Why do they leave?
3. What should the company fix first?

## The Data

| Item | Detail |
|---|---|
| Dataset | Databel customer data ([add the data source and link here]) |
| Size | 6,687 customers, 30 columns |
| Covers | Demographics, contract type, payment method, data and call usage, charges, customer service calls, churn status, and the reason and category for each churned customer |
| Tool | Microsoft Excel (formulas, pivot tables, charts) |

## How I Did It

1. **Prepared the data** (`Databel - Customer` sheet): checked the columns, created a churn flag (1 if the customer left, 0 if not), and grouped customers by age and data usage.
2. **Built an aggregate table** (`Databel - Aggregate` sheet) to summarise customers by group.
3. **Created pivot tables** (`Customer Pivots`, `Churn Analysis`, `Churn Analysis (2)` sheets) to calculate churn rate by contract type, age, plan, payment method, state and reason.
4. **Built an overview dashboard** (`Overview` sheet) with the headline numbers and charts.

**Churn rate** = churned customers divided by total customers in the group.

---

## Key Findings

### 1. Contract type is the biggest driver

| Contract | Customers | Churn rate |
|---|---|---|
| Month-to-month | 3,411 | **46.3%** |
| One year | 1,479 | 11.3% |
| Two year | 1,797 | 2.8% |

Month-to-month customers are 51% of the base but 88% of everyone who left. In their first 12 months, month-to-month customers churn at 53.8%.

### 2. Repeated calls to customer service signal a customer about to leave

| Calls to customer service | Customers | Churn rate |
|---|---|---|
| 0 | 4,056 | 8.9% |
| 1 | 889 | 31.3% |
| 2 | 863 | 36.6% |
| 3 or more | 879 | **95.7%** |

*Caution:* some of these calls may be customers calling to cancel, so the calls may be part of leaving, not only a cause. Either way, a third call is a strong signal to step in.

### 3. Competitors are the main reason customers leave

About **45% of churned customers** left to a competitor. Within that group:

| Reason | Share of competitor-related churn |
|---|---|
| Competitor made a better offer | 37.6% |
| Competitor had better devices | 36.9% |
| Competitor offered more data | 13.7% |
| Competitor offered higher download speeds | 11.8% |

The next biggest reasons are the attitude of the support person (11.3% of all churn) and price (4.1%).

### 4. Unlimited data plans churn twice as often

| Plan | Churn rate |
|---|---|
| Unlimited data | 32.1% |
| No unlimited data | 16.1% |

Customers on the unlimited plan who use less than 5 GB a month churn at **34.7%**, against 12.3% for customers on other plans with the same low usage. They may feel they are paying for more than they use.

### 5. Age matters

| Group | Churn rate |
|---|---|
| Under 30 | 23.0% |
| Other (neither under 30 nor senior) | 24.7% |
| Senior | **38.2%** |

Churn climbs with age, from 22.0% for ages 19 to 28 to 43.8% for ages 79 to 88.

### 6. Payment method

| Payment method | Customers | Churn rate |
|---|---|---|
| Credit card | 2,614 | 14.5% |
| Direct debit | 3,702 | 34.5% |
| Paper cheque | 371 | 38.0% |

### 7. Geography

California stands out at **63.2%** churn, but with only 68 customers. Treat this as a lead to investigate, not a conclusion.

---

## Recommendations

| Priority | Action | Evidence |
|---|---|---|
| 1 | Offer discounts or perks to move month-to-month customers onto one or two-year contracts, starting with new customers in their first 12 months | 88% of churn comes from month-to-month customers |
| 2 | Flag customers after their second support call and give them a proactive retention call | Churn jumps from 37% after 2 calls to 96% after 3 or more |
| 3 | Improve first-call resolution and support training | Support attitude accounts for 11% of churn |
| 4 | Respond to competitors: review offers, device upgrades and data allowances | 45% of churn is to competitors |
| 5 | Offer low-usage unlimited customers a cheaper plan that fits their usage | 34.7% churn for unlimited customers using under 5 GB |
| 6 | Create a support programme for senior customers | 38.2% churn |
| 7 | Encourage automatic card payment and look into why direct debit and cheque customers leave | 34.5% and 38.0% churn, against 14.5% for credit card |
| 8 | Investigate California | 63.2% churn |

## Limitations and Next Steps

- This analysis shows **patterns, not proof of cause**. For example, support calls may be part of cancelling.
- Some groups are small (for example individual states), so their rates can swing widely.
- I did not test the effect of any retention offer. A good next step is to run a small trial.
- **Next:** build a churn prediction model (logistic regression in Python), rebuild the dashboard in Power BI, and estimate the revenue lost to churn.

---

## Files in This Repository

| File | What it is |
|---|---|
| `1_1_data_preparation.xlsx` | The full workbook: data, pivots, charts and dashboard |
| `images/` | Dashboard and chart screenshots |
| `README.md` | This case study |

## About Me

I'm **[Elliot Kumedzro]**, an IT graduate (University of Ghana) building a career in data analytics. I enjoy turning messy data into clear recommendations.

- LinkedIn: [www.linkedin.com/in/elliot-kumedzro-b6570a205]
- GitHub: [github.com/Ellsk](https://github.com/Ellsk)
- Open to freelance projects and remote analyst roles: [kumedzroelliot30@gmail.com]
