# 📊 Vrinda Store - Annual Sales Report 2022  

This project is an **Annual Sales Report (2022)** prepared for **Vrinda Store** to help them understand their customers better and plan strategies to **increase sales in 2023**.  

The report involves **data cleaning, processing, analysis, visualization, and insights generation** using Microsoft Excel.  

---

## 📌 Project Overview  

- **Objective**: Analyze Vrinda Store’s 2022 sales data to uncover trends, customer behavior, and actionable insights.  
- **Tools Used**: Microsoft Excel (Data Cleaning, Pivot Tables, Charts, and Dashboards).  
- **Key Deliverables**:  
  - Cleaned and structured dataset.  
  - Sales dashboard with interactive visualizations.  
  - Actionable business insights and recommendations.  

---

## 🔧 Process  

1. **Data Cleaning**    
   - Standardized formats (Gender, Qty) {There were no missing values to handle}.  

2. **Data Processing**  
   - Created calculated fields Age Group & Month (Highlighted in yellow) using formulas, and then pasted it as values to prevent the system from slowing down. The formulas used are:
        - =IF(E14>50,"Senior",IF(E14>20,"Adult",IF(E14>13,"Teenager",IF(E14<13,"Child")))) {Created Age Group}
        - =TEXT(F1273,"mmm") {Created Month Field}
   - Organized data for pivot tables and dashboards.  

3. **Data Analysis**  
   During the analysis, the following business questions were solved:  
   - 📊 Compare the **sales and orders** using a single chart.  
   - 📅 Identify which **month had the highest sales and orders**.  
   - 👩‍🦱 Determine **who purchased more - men or women in 2022**.  
   - 📦 Analyze the **different order statuses** in 2022.  
   - 🏆 List the **top 5 states contributing to sales**.  
   - 👩‍🦳 Study the **relation between age and gender** based on number of orders.  
   - 🛒 Find out which **channel contributed to maximum sales**. 

4. **Data Visualization**  
   Created an interactive **Dashboard** in Excel with the following visualizations:  

   - **Sales vs Orders Chart** → Compared monthly sales revenue and order count in a single view.  
   - **Men vs Women Pie Chart** → Showed purchase distribution, highlighting that women contributed more (64%) than men (36%).  
   - **Order Status Bar Chart** → Displayed order outcomes (Delivered, Cancelled, Returned, Refunded).  
   - **Top 5 States Bar Chart** → Identified Maharashtra, Karnataka, Uttar Pradesh, Telangana, and Tamil Nadu as the top-performing states.  
   - **Age & Gender Analysis Bar Chart** → Showed the relation between age groups and gender contribution, with adults (21–49) as the highest contributors.  
   - **Channel Contribution Pie Chart** → Compared different sales channels (Amazon, Myntra, Flipkart, etc.), showing Amazon as the leading contributor followed by Myntra and Flipkart.  
   - **Slicers for Interactivity** → Added filters for Month, Channel, and Category to dynamically explore the data.  

---

## 📈 Insights  

- 👩 Women are more likely to buy compared to men.  
- 📍 Maharashtra, Karnataka, and UP are the top 3 states for sales.  
- 🧑 Adult age group (21–49) contributes the most to sales.  
- 🛒 Amazon, Myntra, and Flipkart are the top-performing sales channels.  

---

## ⚡Conclusion & Next Steps  

To **increase sales in 2023**, Vrinda Store should:  

- Target **women customers (21–49 age group)**.  
- Focus marketing campaigns on **Maharashtra, Karnataka, and UP**.  
- Provide **discounts and offers** on channels like **Amazon, Myntra, and Flipkart**.  

---