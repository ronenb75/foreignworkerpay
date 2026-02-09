# Foreign Worker Payroll System (Israel) - User Manual & System Logic

## 1. System Overview
This system is a specialized tool designed to manage the payroll of foreign workers in Israel (specifically in caregiving and agriculture sectors). It handles unique regulatory requirements, such as the 6-day work week, specific sectoral deductions, and complex social benefit accruals.

The system is **Serverless and Private**. It runs entirely in your browser using a single file. Data is saved by downloading a file to your computer and restored by uploading it back.

---

## 2. Payment Structure & Logic

### A. The Monthly Pay Formula
The system builds the "Gross Pay" using a specific layer logic to ensure compliance with Israeli labor laws.

**Formula:** `Net Pay = (Base + Extras - Absence) - Deductions`

| Component | Logic | Calculation Method |
| :--- | :--- | :--- |
| **Base Salary** | The fixed monthly wage. Covers standard work days + holidays not worked. | Fixed Amount (e.g., ₪5,800) |
| **Daily Rate** | The value of one work day. | `Base Salary / 25` (Standard divisor for 6-day week) |
| **Rest Days (Weekends)** | Payment for working on the weekly rest day (Shabbat/Sunday). | `Count * Free Day Rate` |
| **Holidays (Worked)** | Increased pay for working on a holiday (150% total value). | `Base (100%) + (Free Day Rate - Daily Rate)` |
| **Sick / Leave** | Adjustments for days not worked. | See detailed sections below. |

### B. Deductions
The system supports fixed monthly deductions permitted by law.
1.  **Health Insurance:** Fixed amount (capped by regulations).
2.  **Accommodation:** Fixed amount (varies by region/ownership).
3.  **Food Expenses:** Fixed amount for subsistence.

---

## 3. Social Benefits & Accruals (The "Savings" Bucket)

These benefits accrue in the background and are typically paid upon termination, though Pension/Severance must be deposited monthly into a fund if one exists.

### A. Eligibility Gating (The 7th Month Rule)
* **Months 1-6:** No Pension or Severance is accrued (unless agreed otherwise).
* **Month 7+:** Pension and Severance accrue from this point onward. **This system calculates accrual starting strictly from Month 7.**

### B. Pension & Severance Logic
The system tracks two parallel funds based on the **Base Salary** of that specific month.

| Fund | Rate | Condition |
| :--- | :--- | :--- |
| **Gemel (Pension)** | **6.5%** | Employer contribution. Accrues from Month 7. |
| **Severance (Pitsuim)** | **6.0%** or **8.33%** | **6%** is the standard monthly deposit (Section 14). <br>**8.33%** is the target liability if the worker is fired (1 month pay per year). |

### C. Annual Leave (Hofsha)
Workers earn leave days every month. Unused days carry over.
* **Usage:** If a worker takes leave, they get their regular Base Salary, but the "Leave Balance" decreases.
* **Redemption:** At the end of employment, unused days are paid out based on the **Last Salary**.

**Accrual Table:**
| Tenure (Years) | Days per Year | Monthly Accrual |
| :--- | :--- | :--- |
| 0 - 5 | 14 days | 1.17 |
| 6 | 16 days | 1.33 |
| 7 | 18 days | 1.50 |
| 8+ | +1 day/year | ... |

### D. Convalescence Pay (Havra'a)
* **Eligibility:** Worker must complete **12 full months**.
* **Accrual:** Years 1: 5 days, Years 2-3: 6 days, increasing with tenure.
* **Value:** `Days * Current Official Rate` (Default ₪418).

---

## 4. Sick Pay Logic (The 0-50-100 Rule)
Sick pay is calculated per "Incident" (a continuous sequence of sick days).

| Day of Incident | Pay Rate | System Calculation |
| :--- | :--- | :--- |
| **Day 1** | **0%** (Unpaid) | Deducts 1 full daily rate from Base Salary. |
| **Day 2** | **50%** | Deducts 0.5 daily rate from Base Salary. |
| **Day 3** | **50%** | Deducts 0.5 daily rate from Base Salary. |
| **Day 4+** | **100%** | No deduction (Paid fully via Base Salary). |

* **Bank:** Workers earn 1.5 sick days/month (Max 90). Using sick days reduces this bank.

---

## 5. End of Employment (Termination)
The system generates a final audit report calculating the total payout liability.

1.  **Severance Finalization:**
    * Iterates through every month of employment.
    * If **Resigned:** Sums the 6% contributions accumulated.
    * If **Fired:** Sums 8.33% contributions.
2.  **Leave Cashout:** `Remaining Days * (Current Base / 25)`.
3.  **Havra'a Cashout:** `Remaining Days * Current Rate`.

---

## 6. Audit & Compliance Features
* **Change Log:** If you edit a past month's data (e.g., retroactively fixing a salary), the system records a timestamped log entry of what changed.
* **Bituach Leumi (National Insurance):** A dedicated tool to calculate the quarterly payment due (Sum of Gross Pay for 3 months $\times$ Rate).
* **PDF Reports:**
    * **Payslip:** Detailed monthly breakdown for the worker.
    * **Termination Report:** 4-page detailed audit including a month-by-month history table.