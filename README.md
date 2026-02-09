# BMTC Performance Analysis Dashboard (Power BI)

## Overview
This project analyses the operational, financial, and service performance of Bangalore Metropolitan Transport Corporation (BMTC) using official year-wise data sourced from Data.gov.in. The dashboard evaluates operational efficiency, financial sustainability, and demand recovery trends, with a special focus on the COVID disruption period.

---

## Data Source
The dataset is based on official BMTC year-wise physical and financial performance reports covering multiple years after BMTC’s bifurcation in 1997.

It includes:
- Operational metrics (Service KM, Fleet, Staff, Efficiency)
- Financial metrics (Revenue, Cost, Margin, EPKM, CPKM)
- Demand & quality indicators (Passengers, Load Factor, Breakdowns, Accidents)

---

## Data Preparation & Modeling

- Combined physical and financial datasets into a unified analytical model
- Converted data into long format for better analysis
- Cleaned EV annotations (e.g., 565+30EV) into numeric values
- Converted all metrics to numeric format and handled missing values
- Created derived KPIs such as:
  - Service Efficiency
  - Margin per KM
- Built a star schema model with a Year dimension to ensure consistent time-based filtering across tables

---

## Dashboard Structure

### 1. Executive Overview
- Shows overall operational scale and recovery trends
- COVID caused sharp decline in service and revenue, followed by strong recovery
- Efficiency improved despite reduced fleet and staff
- BMTC operates at structural financial deficit

### 2. Operational Efficiency
- Service efficiency improved significantly over time
- Fleet utilisation recovered post-COVID
- Cancelled kilometers reduced → improved reliability
- Workforce productivity improved and management structure became leaner

### 3. Financial Performance
- Costs consistently higher than revenue → structural deficit
- Revenue efficiency (EPKM) improved post-COVID
- Financial sustainability depends partly on subsidy and non-fare revenue

### 4. Demand & Quality
- Passenger demand dropped during COVID but recovered strongly
- Load factor improved → better utilisation
- Breakdowns and accidents reduced → improved reliability and safety

---

## Key Insights

- COVID caused the biggest operational and financial disruption
- Post-COVID recovery driven by efficiency, not expansion
- Fleet and staff reduced but productivity improved
- Revenue efficiency improved but margin remains negative
- Demand and service quality improved significantly

---

## Recommendations

**Operational**
- Continue route optimisation using demand data
- Dynamic scheduling based on passenger flow
- Expand EV fleet for fuel efficiency

**Financial**
- Increase non-fare revenue (ads, rentals, partnerships)
- Improve revenue per KM through pricing and utilisation
- Focus on fuel and maintenance cost optimisation

**Demand & Service Quality**
- Improve service frequency on high-demand routes
- Use smart ticketing and demand forecasting
- Implement predictive maintenance
- Continue safety and operational monitoring

---

## Conclusion

BMTC has transitioned from scale-driven growth to efficiency-driven operations. Operational productivity and demand utilisation improved, but long-term sustainability requires improving revenue efficiency and reducing structural cost gaps.
