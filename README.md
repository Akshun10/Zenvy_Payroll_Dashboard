# ZENVY – AI Powered Payroll  
## HR Intelligence Dashboard (Power BI)

This project was created as a **Data Analytics Intern sample task** for **ZENVY – AI Powered Payroll**.  
The objective is to transform raw payroll data into **executive-level HR intelligence** by detecting payroll risks, inefficiencies, and anomalies using **Power BI**.

---

## 📌 Project Objectives
- Design an **HR Intelligence Dashboard**
- Define **15+ payroll KPIs**
- Detect payroll risks:
  - Salary leakage
  - Overtime abuse
  - Ghost employees
- Handle data issues:
  - Missing attendance
  - Duplicate salary credits
- Deliver **executive insights**, not just charts

---

## 📂 Project Files
- **ZENVY_Payroll_Cleaned.csv** – Cleaned and enriched payroll dataset with derived intelligence columns  
- **Zenvy_payroll_Dashboard.pbix** – Power BI dashboard file  
- **Zenvy_payroll_Dashboard.pdf** – Dashboard export for quick preview  

---

## 🧹 Data Cleaning & Preparation
The raw payroll dataset was cleaned and enhanced using rule-based payroll intelligence logic. No original values were modified; instead, analytical columns were derived to support risk detection and KPI calculations.

Derived columns include:
- **Expected_Salary** = Monthly_Salary + Overtime_Pay  
- **Salary_Variance** = Salary_Credit_Amount − Expected_Salary  
- **Salary_Leakage_Flag** – Identifies overpayments  
- **Ghost_Employee_Flag** – Identifies inactive employees receiving salary  
- **Missing_Attendance_Flag** – Flags missing attendance records  
- **Overtime_Abuse_Flag** – Flags excessive overtime usage  

---

## 📊 Payroll KPIs (15+)
- Total Payroll Cost  
- Average Salary  
- Payroll Accuracy %  
- Salary Leakage Amount  
- Salary Leakage Count  
- Ghost Employees Count  
- Overtime Abuse Count  
- Overtime Cost  
- Overtime Cost %  
- Missing Attendance Count
- Active vs Inactive Payroll Cost  
- Department-wise Payroll Cost  
- Department-wise Overtime Abuse  
- Department-wise Ghost Employees  

---

## 🚨 Risk Detection Logic
- **Salary Leakage:** Salary credited greater than expected salary  
- **Overtime Abuse:** Excessive overtime hours beyond defined thresholds  
- **Ghost Employees:** Inactive employees still receiving salary  
- **Missing Attendance:** Blank or unavailable attendance data  
- **Duplicate Salary Credits:** Multiple salary entries for the same employee in a payroll period  

---

## 📈 Dashboard Overview
- **Executive Overview:** High-level KPIs, payroll accuracy, headcount, and executive insights  
- **Risk & Fraud Detection:** Salary leakage, ghost employees, and overtime abuse by department  
- **Attendance & Overtime:** Attendance patterns and overtime distribution with department filters  

---

## 🧠 Executive Insights
- A significant portion of payroll leakage is driven by overtime abuse and attendance gaps  
- Multiple inactive employees continue to receive salary, indicating payroll control risks  
- High overtime does not consistently translate into higher productivity across departments  

---

## 🛠 Tools & Technologies
- **Power BI Desktop**
- **DAX (Data Analysis Expressions)**
- **CSV-based Data Cleaning & Feature Engineering**

---

## 🎯 Outcome
This dashboard enables proactive payroll risk detection, improves payroll accuracy, and supports data-driven HR and finance decision-making aligned with ZENVY’s AI-powered payroll vision.

---

## 👤 Author
**Akshun Sharma**

---
