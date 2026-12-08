# Customer Support Survey & Operations Analysis (Power BI)

![Power BI](https://img.shields.io/badge/Power%20BI-Desktop-F2C811?style=flat&logo=powerbi&logoColor=black)
![Power Query](https://img.shields.io/badge/ETL-Power%20Query-217346?style=flat)
![DAX](https://img.shields.io/badge/Modeling-DAX-0078D4?style=flat)

## Project Overview
**Customer Support Survey & Operations Analysis** is an end-to-end Business Intelligence project built in **Power BI** across **5,000 matched customer support cases and post-support survey records**. Developed for the **Deep_Tech / WESOnline Mentorship Program**, this dashboard bridges operational speed metrics with customer-reported resolution outcomes to help support leaders identify bottlenecks and improve service quality.

---

## Dashboard Preview
![Dashboard Overview](images/dashboard_overview.png)
*(Replace `images/dashboard_overview.png` with your final Power BI dashboard screenshot)*

---

## Problem Statement
Support teams frequently optimize for ticket closure speed—such as First Contact Resolution (FCR)—without verifying whether the customer's actual issue was solved. Across 5,000 surveyed cases:
- A **60.6% FCR rate** conceals an overall customer-reported resolution rate of just **54.8%** (leaving **45.2%** of surveyed customers unresolved).
- Escalated cases average **49 minutes** of net handling time compared to **21 minutes** for non-escalated tickets.
- Disconnected case logs and survey tables prevent supervisors from pinpointing where closures fail across channels, offices, vendors, and agent experience levels.

---

## Key Metrics (5,000 Surveyed Cases)
| Metric | Value | Operational Context |
| :--- | :---: | :--- |
| **Total Surveyed Cases** | **5,000** | Inner-joined matched case and survey records |
| **Issue Resolution Rate** | **54.8%** | Customer-verified issue resolution (`SURVEY__SOLVED_ISSUE`) |
| **First Contact Resolution (FCR)** | **60.6%** | Tickets resolved on initial contact (`CASE__IS_FCR`) |
| **Escalation Rate** | **19.8%** | Cases escalated beyond first-line handling |
| **Avg Net Handling Time** | **27.49 mins** | Average active handling time per case |

---

## Key Analytical Findings
1. **Escalation Time vs. Resolution Trade-Off:** Escalated cases more than double handling duration (**49 minutes** vs. **21 minutes** for non-escalated cases) while producing only a modest resolution lift (**57.88%** vs. **54.04%**).
2. **FCR Speed vs. True Resolution Gap:** High FCR rates do not guarantee customer satisfaction—nearly half of surveyed customers still report unresolved issues, signaling premature ticket closures without root-cause verification.
3. **Unattributed / Blank Queue Bottleneck (`986 Cases`):** Cases with blank agent/channel attribution account for **19.7%** of volume and show an **87.02% FCR rate** and **3.85% escalation rate**, yet suffer the lowest resolution rate (**38.13%**) and highest handling time (**31.02 minutes**).
4. **Agent Experience Gap:** Experienced agents (`IS_NEWBIE = False`) achieve a **59.35%** resolution rate compared to **55.56%** for newer hires (`IS_NEWBIE = True`), despite new hires escalating slightly less (**20.40%** vs. **24.29%**).
5. **Channel Performance Differences:** **Consumer** support drives **70.1%** of volume (**3,507 cases**, **59.60%** resolution), whereas **Business** support (**473 cases**, **54.55%** resolution) experiences higher escalations (**28.75%**) and longer handling times (**29.65 minutes**).

---

## Actionable Recommendations
- **Audit & Re-route Unassigned (`Blank`) Queues:** Investigate the **986** unattributed cases (**38.13%** resolution) to tighten automated-to-human handoffs and prevent unresolved closures.
- **Pair FCR Targets with Resolution Verification:** Introduce closing confirmation checks so first-contact speed translates into verified customer issue resolution.
- **Strengthen Onboarding Escalation Guardrails:** Provide new hires with clear escalation criteria for complex tickets to close the **3.79 percentage point** resolution gap.
- **Streamline Tier-2 Business Support:** Establish dedicated technical escalation workflows for B2B inquiries where escalation rates (**28.75%**) and handling times run highest.

---

## Tools & Methodology
1. **Data Cleaning & Modeling (Power Query):** Standardized double-underscore column names (`CASE__ID`, `SURVEY__SOLVED_ISSUE`), validated data types, and merged `case_data` and `survey_data` via an inner join into a unified **5,000-row** `Customer_Cases` model.
2. **Metric Engineering (DAX):** Built a centralized `_Measures` table containing **10 custom DAX measures** to dynamically evaluate resolution rates, FCR, escalations, and net handling times across filter contexts.
3. **Interactive Visualization (Power BI Desktop):** Designed an executive top-down layout featuring headline KPI cards, dual-axis combo charts, matrix breakdowns, and slicers for **Office Location**, **Support Type**, and **Vendor Name**.

---

## Author
**Muhammad Kamal Ahmad**  
- **Program:** Deep_Tech / WESOnline Mentorship Program  
- **Tools:** Power BI, Power Query, DAX, PowerPoint
