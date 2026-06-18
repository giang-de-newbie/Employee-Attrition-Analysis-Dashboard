# Employee Attrition Analysis Report

<p align="center">
   <img src="Dashboard.jpg" alt="Employee Attrition Analysis Dashboard" width="100%">
</p>

---

## Table of Contents

1. [Introduction & Motivation](#1-introduction--motivation)
2. [Dataset Overview](#2-dataset-overview)
3. [Key Metrics Summary](#3-key-metrics-summary)
4. [Analysis & Findings](#4-analysis--findings)
   - 4.1 [Attrition Rate by Overtime Band](#41-attrition-rate-by-overtime-band)
   - 4.2 [Employee Attrition by Tenure](#42-employee-attrition-by-tenure)
   - 4.3 [Attrition Rate by Salary Band](#43-attrition-rate-by-salary-band)
   - 4.4 [Attrition Rate by Job Role](#44-attrition-rate-by-job-role)
   - 4.5 [Attrition Rate by Distance From Home](#45-attrition-rate-by-distance-from-home)
5. [Key Insights & Conclusions](#5-key-insights--conclusions)
6. [Recommendations](#6-recommendations)

---

## 1. Introduction & Motivation

Employee attrition — the gradual reduction of a workforce through voluntary or involuntary departures — is one of the most costly and disruptive challenges modern organizations face. Industry research suggests that replacing a single employee can cost anywhere from 50% to 200% of that employee's annual salary once recruitment, onboarding, lost productivity, and institutional knowledge loss are included.

This report looks at the problem from a practical business angle:

- **Why are employees leaving?** Understanding the root causes of attrition is essential to designing effective retention strategies.
- **Who is most at risk?** Identifying high-risk segments allows HR teams to intervene proactively rather than reactively.
- **What levers can management pull?** By mapping attrition rates across multiple dimensions (overtime, salary, tenure, commute), we can pinpoint actionable areas for improvement.

With a workforce of **10,000 employees** and an attrition rate above **20%**, the organization is dealing with a meaningful operational and financial issue. The goal of this analysis is to turn raw HR data into clear, evidence-based insights that can support better decisions.

---

## 2. Dataset Overview

The dataset used in this analysis contains records for **10,000 employees** across multiple HR dimensions, including:

| Feature | Description |
|---|---|
| `Employee Status` | Active or Departed |
| `Salary` | Annual compensation in USD |
| `Overtime Hours` | Weekly average overtime hours worked |
| `Age` | Employee age |
| `Tenure` | Years of service at the company |
| `Job Role` | Functional department/position |
| `Distance From Home` | Proximity category to the workplace |

The dataset was collected from the company's internal HRIS (Human Resource Information System) and covers historical records including employees who have already departed (labeled data), making it suitable for attrition analysis.

To make the analysis easier to interpret, some continuous fields were grouped into business-friendly categories. The screenshots below show how the age, salary, and commute-distance groups were defined.

<p align="center">
   <img src="Age_Group.png" alt="Age group conditional column setup" width="85%">
</p>

<p align="center">
   <img src="Salary%20Band.png" alt="Salary band conditional column setup" width="85%">
</p>

<p align="center">
   <img src="Distance%20From%20Home.png" alt="Distance from home group conditional column setup" width="85%">
</p>

---

## 3. Key Metrics Summary

The following high-level metrics were computed from the processed dataset:

| Metric | Value |
|---|---|
| **Total Employees** | 10,000 |
| **Active Employees** | 8,000 |
| **Employees Who Left** | 2,000 |
| **Overall Attrition Rate** | **20.28%** |
| **Average Salary** | $89,800 |
| **Average Overtime Hours** | 24.25 hrs/week |
| **Average Employee Age** | 41 years |

> **Highlight:** With 1 in 5 employees leaving, the attrition rate is critically high and warrants immediate strategic action.

---

## 4. Analysis & Findings

### 4.1 Attrition Rate by Overtime Band

| Overtime Band | Attrition Rate |
|---|---|
| None | **25.00%** |
| Low (1–10 hrs) | 19.63% |
| Moderate (11–20 hrs) | 20.60% |
| High (21–30 hrs) | 19.94% |
| Very High (30+) | 20.37% |

**Finding:** Employees with **no overtime** have the highest attrition rate at **25%**. That is a little counterintuitive at first glance, but it suggests that low engagement or reduced involvement may matter more than overtime alone. Employees who work moderate to high overtime stay clustered around the 20% mark, which points to a fairly consistent baseline risk across working patterns.

---

### 4.2 Employee Attrition by Tenure

The line chart tracking attrition rate and headcount of employees who left across tenure years (0–14) reveals a **volatile pattern**:

- Attrition rate fluctuates significantly during the **first 8 years**, with notable peaks and troughs.
- The **highest number of employees left** (≈155) occurred around **Year 8**, coinciding with a peak in attrition rate (~22%).
- After Year 8, both the attrition rate and the number of departures trend **downward**, suggesting that long-tenured employees are significantly more retained.

**Finding:** The **early-to-mid career window (Years 1–8)** is the highest-risk period for attrition. Retention programs should focus especially on employees who are still building momentum in their first decade with the company.

---

### 4.3 Attrition Rate by Salary Band

| Salary Band | Attrition Rate |
|---|---|
| < $50K | 18.99% |
| $50K – $75K | 20.54% |
| $75K – $100K | **21.29%** |
| $100K – $125K | 21.00% |
| $125K+ | 19.28% |

**Finding:** Attrition does **not** drop in a straight line as pay increases. The mid-range salary bands ($75K–$125K) show the highest attrition, while the lowest-paid (<$50K) and highest-paid ($125K+) employees leave less often. That pattern suggests mid-career employees in competitive pay ranges may be more likely to receive and accept outside offers.

<p align="center">
   <img src="Salary%20Band.png" alt="Attrition rate by salary band" width="85%">
</p>

---

### 4.4 Attrition Rate by Job Role

| Job Role | Attrition Rate |
|---|---|
| Developer | **20.63%** |
| Manager | 20.47% |
| Analyst | 20.11% |
| Sales | 18.96% |

**Finding:** Attrition rates are **fairly similar across all job roles**, ranging from 18.96% to 20.63%. Developers have the highest risk, which lines up with the wider market demand for technical talent. Sales employees show the lowest attrition, possibly because commission-based pay makes retention more attractive.

---

### 4.5 Attrition Rate by Distance From Home

| Distance Category | Attrition Rate |
|---|---|
| Very Close | 20.03% |
| Close | 20.24% |
| Moderate | 20.08% |
| Far | **19.32%** *(lowest)* |
| Very Far | **20.54%** *(highest)* |

**Finding:** Distance from home has only a **small effect** on attrition. Employees who live very far from work show the highest attrition (20.54%), but the gap across categories is still narrow at roughly 1.2 percentage points. Commute distance does not seem to be a main driver on its own, although it may make other frustrations worse.

<p align="center">
   <img src="Distance%20From%20Home.png" alt="Attrition rate by distance from home" width="85%">
</p>

---

## 5. Key Insights & Conclusions

Putting the findings across all five dimensions together, a few themes stand out:

1. **Attrition looks systemic rather than isolated.** With rates hovering near 20% across nearly every segment — job role, salary band, distance, and overtime level — the issue does not appear to be limited to one group. That points to broader organizational or cultural factors.

2. **The first 8 years are the highest-risk tenure window.** Employees are most likely to leave during their mid-career years, which suggests gaps in career development, growth opportunities, or engagement during the middle of the employee lifecycle.

3. **Compensation alone is not enough to keep people.** The non-linear relationship between salary and attrition rate implies that employees are weighing factors beyond pay, including career growth, flexibility, and culture.

4. **Disengaged employees (no overtime) are the most likely to leave.** The 25% attrition rate in the "No Overtime" group may reflect low engagement or weaker connection to meaningful work, which can be a stronger predictor of departure than burnout alone.

5. **Role-specific attrition is only slightly different across functions.** The small gap between the highest (Developer, 20.63%) and lowest (Sales, 18.96%) role-based attrition rates suggests that role-specific interventions by themselves will not be enough. A broader retention strategy is needed.

---

## 6. Recommendations

Based on the analysis, the following recommendations are proposed:

| Priority | Action | Target Segment |
|---|---|---|
| 🔴 High | Implement structured **career development programs** with clear milestones at Years 2, 5, and 8 | All employees, especially tenure 1–8 |
| 🔴 High | Run **stay interviews** with employees in the $75K–$125K salary band to surface non-monetary pain points | Mid-salary earners |
| 🟠 Medium | Review **employee engagement scores** for people with no overtime and check workload distribution and inclusion | Zero-overtime employees |
| 🟠 Medium | Build **retention packages** for Developers and Managers that go beyond base salary, such as equity, flexibility, and learning budgets | Technical and managerial roles |
| 🟡 Low | Introduce **flexible work arrangements** (remote/hybrid) to soften the impact of commute distance | Very Far commuters |
| 🟡 Low | Set up **early-tenure mentorship programs** to strengthen commitment in the first 3 years | New hires (0–3 years) |

---

*Report prepared from the Employee Attrition Analysis Dashboard. The data reflects HR records for 10,000 employees, and all figures are based on processed and aggregated HR data.*
