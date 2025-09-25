# Blinkit Data Analysis with Python

### **1. Project Overview**
This project involves a comprehensive data analysis of Blinkit's sales and inventory data. The goal was to identify key business insights and opportunities for optimization by analyzing sales performance, customer satisfaction, and inventory distribution. The analysis was conducted using Python, leveraging libraries like Pandas for data manipulation, and Matplotlib and Seaborn for data visualization.

### **2. Dataset**
The dataset used in this analysis is `blinkit_data.csv`, which contains 12 columns and 8523 rows. Key features include:
-   **Sales**: The target variable, representing total sales for an item.
-   **Item-related features**: `Item Fat Content`, `Item Identifier`, `Item Type`, `Item Visibility`, `Item Weight`, and `Rating`.
-   **Outlet-related features**: `Outlet Establishment Year`, `Outlet Identifier`, `Outlet Location Type`, `Outlet Size`, and `Outlet Type`.

### **3. Business Requirements & KPIs**
The analysis focused on addressing specific business questions by calculating key performance indicators (KPIs) and creating various visualizations.

#### **Key Performance Indicators (KPIs):**
-   **Total Sales**: ₹1,201,681
-   **Average Sales**: ₹141
-   **Number of Items Sold**: 8,523 units
-   **Average Ratings**: 4.0

### **4. Analysis & Visualizations**
The following charts were created to answer specific business questions and provide actionable insights:

| Visualization | Objective | Key Insight |
| :--- | :--- | :--- |
| **Pie Chart** | **Total Sales by Fat Content** | Compares the sales contribution of 'Regular' vs 'Low Fat' items. The analysis showed a higher contribution from `Low Fat` items. |
| **Bar Chart** | **Total Sales by Item Type** | Identifies the top-performing item types in terms of total sales. `Fruits and Vegetables` and `Snack Foods` were the highest-selling categories. |
| **Stacked Bar Chart** | **Fat Content by Outlet Location** | Assesses how item fat content sales vary across different outlet location types (Tier 1, 2, 3). This helps identify location-specific preferences for product categories. |
| **Line Chart** | **Total Sales by Outlet Establishment Year** | Evaluates how the age of an outlet influences its total sales. The chart shows a trend of sales performance over the years. |
| **Pie Chart** | **Sales by Outlet Size** | Analyzes the correlation between outlet size (`Small`, `Medium`, `High`) and total sales. The findings indicate which outlet sizes are most profitable. |
| **Horizontal Bar Chart** | **Sales by Outlet Location** | Displays the geographic distribution of sales, revealing which location types contribute the most to overall revenue. `Tier 1` locations had the highest total sales. |

### **5. Tools & Libraries**
-   **Programming Language**: Python
-   **Libraries**:
    -   `pandas` for data manipulation and cleaning.
    -   `numpy` for numerical operations.
    -   `matplotlib.pyplot` and `seaborn` for creating data visualizations.

---

### **6. Conclusion & Recommendations**
Based on the analysis, here are the key takeaways and recommendations:
-   Focus on **Low Fat** products, as they contribute significantly to total sales.
-   Optimize inventory for **high-performing item types** like 'Fruits and Vegetables' and 'Snack Foods'.
-   Open new outlets or expand existing ones in **Tier 1 locations** to capitalize on their high sales potential.
-   Further investigation into the sales performance of outlets based on their **establishment year** could reveal long-term growth patterns.
