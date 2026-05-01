# Data-Driven Analysis of Uber Trips: Demand, Pricing & Operational Insights

## Overview
Does an Uber ride follow a predictable pattern, or is pricing and demand more random than we think?

This project explores Uber trip data using Tableau to uncover patterns in demand, pricing behavior, and operational efficiency across cities. The analysis focuses on understanding how trips behave across different dimensions such as distance, time, and trip status.

---

## Objectives
- Understand trip demand across cities  
- Analyze pricing behavior (distance vs fare)  
- Evaluate operational performance through cancellations  
- Identify patterns in time-based ride activity  

---

## Dataset
The dataset consists of trip level information including:
- City  
- Trip Status (Completed / Cancelled / No-show)  
- Distance (km)  
- Fare Amount  
- Pickup Time  

> ⚠️ Note: The dataset shows relatively uniform distribution across variables, which may limit strong real-world patterns.

---

## Dashboard Overview
An interactive Tableau dashboard was built to analyze the data, including:

### Key Metrics (KPIs)
- Total Trips  
- Cities  
- Average Fare  
- Total Drivers  
- Total Riders  
- Total Distance  

### Visualizations
- Distance Distribution  
- Fare Distribution  
- Status Distribution  
- City-wise Analysis  
- Status-wise Analysis  
- Time-Based Analysis (Heatmap)  
- Cancellation Rate by City  
- Distance vs Fare (Scatter Plot)  

---

## Key Insights

### Pricing Behavior
A strong positive relationship exists between distance and fare, indicating a consistent distance-based pricing model.  
However, increased variability at higher distances suggests possible dynamic pricing factors such as surge pricing or ride-type differences.

### Cancellation Analysis
Cancellation rates remain relatively consistent across cities (~10%), indicating stable operational performance.  
No city shows extreme deviation, suggesting uniform service conditions.

### Distance Patterns
Most trips fall within short to medium distance ranges, highlighting Uber’s primary use for daily commuting.

### Time-Based Patterns
Trip distribution across hours appears relatively uniform.  
A heatmap was used to highlight subtle differences due to lack of strong variation.

### City-Level Insights
Trip volume and performance metrics across cities appear evenly distributed, indicating balanced demand across locations.

---

## Limitations
- The dataset shows a high level of uniformity across multiple variables  
- This limits the ability to identify strong real-world trends such as peak demand hours  
- The dataset may be synthetic or evenly distributed  

---

## Tools & Technologies
- Tableau  
- Data Visualization  
- Exploratory Data Analysis (EDA)  

---

## Dashboard Preview
![alt text](<Dashboard/Uber Dashboard 1.png>)
![alt text](<Dashboard/Uber Dashboard 2.png>)
---
