# Maritime Terminal Efficiency & Optimization Dashboard  
**DataDNA Dataset Challenge Submission**

---

## 📌 Overview
This project was developed as part of the **DataDNA Dataset Challenge**, focusing on operational efficiency in maritime logistics. Following the 2021 Suez Canal disruption, Global Maritime Solutions experienced inconsistent cargo handling times across terminals, with some operating beyond optimal capacity while others remained underutilized.

The objective of this dashboard is to analyze operational performance and recommend terminal allocation strategies to reduce cargo movement time by **15%**.

---

## 🎯 Business Objectives
- Identify operational bottlenecks across terminals  
- Detect underperforming vessel categories and regions  
- Analyze factors influencing cargo movement duration  
- Recommend terminal allocation strategies to improve efficiency  

---

## 📂 Data Model
The dataset follows a **star schema** structure:

### Fact Table
- Cargo movement records  
- Container count  
- Move duration  

### Dimension Tables
- `dim_terminal` — terminal location, region  
- `dim_vessel` — vessel category, build year  
- `dim_time` — date hierarchy and shift classification  

---

## 📊 Dashboard Pages

### Page 1 — Suez Disruption Impact Analysis
**Objective:** Identify disruption timing and operational impact  

**Key Insights**
- Throughput dropped during the disruption window  
- Vessel activity declined while movement duration increased  
- Regional performance varied across hubs  

**Visuals**
- Cargo volume & movement duration trend  
- Region comparison (Pre/During/Post disruption)  
- Vessel category comparison  
- Disruption insight annotation  

---

### Page 2 — Terminal Bottleneck Analysis
**Objective:** Detect congestion and capacity imbalance  

**Key Insights**
- High-volume terminals show longer movement duration  
- Bottlenecks concentrated in specific regions  
- Terminal utilization varies significantly  

**Visuals**
- Volume vs duration scatter plot  
- Top 10 slowest terminals  
- Top 10 highest volume terminals  
- Terminal performance summary table  

---

### Page 3 — Operational Efficiency Drivers
**Objective:** Identify root causes of delays  

**Key Insights**
- Certain vessel categories underperform  
- Older vessels correlate with longer movement time  
- Shift timing impacts operational efficiency  
- Regional differences affect performance  

**Visuals**
- Vessel age buckets vs duration  
- Vessel category comparison  
- Shift performance analysis  
- Vessel age vs duration scatter plot  
- Region × vessel category heatmap  

---

### Page 4 — Terminal Optimization Strategy
**Objective:** Recommend operational improvements  

**Key Insights**
- Underutilized terminals can absorb excess volume  
- Load redistribution reduces congestion  
- 15% reduction target achievable  

**Visuals**
- Optimization scatter matrix  
- Underutilized terminals bar chart  
- Recommendation table with action logic  

---

## 📈 Key Metrics
- Total Containers  
- Average Move Duration  
- Bottleneck Count  
- Efficiency Score  
- Target Move Duration (-15%)  
- Improvement Gap  

---

## 🧠 Methodology
- Calculated vessel age from build year  
- Created vessel age buckets for lifecycle analysis  
- Defined bottleneck terminals using duration and volume thresholds  
- Derived optimization actions based on performance vs target  
- Applied shift classification for operational timing analysis  

---

## 🎯 Final Recommendation
Redistributing cargo from congested high-volume terminals to underutilized terminals can reduce average cargo movement time by approximately **15%**, improving overall terminal efficiency.

---

## Power BI Report Access

* [Click to download Power BI file](/Power%20BI%20Representation.pbix)

---

## 🛠 Tools Used
- Power BI  
- DAX  
- Data Modeling (Star Schema)  
- Operational Performance Analytics  

---

## 📍 Outcome
This dashboard enables decision-makers to:
- Identify congestion points  
- Understand operational inefficiencies  
- Optimize terminal allocation  
- Improve cargo movement performance  

---

## 🚀 Challenge Context
This project was completed as part of the **DataDNA Dataset Challenge**, demonstrating analytical storytelling, operational insight generation, and prescriptive decision-making using Power BI.

---

## Author

**Doobem**  
Data Analyst  

- LinkedIn: [doobemoguzie](https://www.linkedin.com/in/prosper-oguzie-54a706336) 
- GitHub: [Doobemoguzie](https://github.com/Doobemoguzie)
- Contact: [Prosperoguzie379@gmail.com](prosperoguzie379@gmail.com)

