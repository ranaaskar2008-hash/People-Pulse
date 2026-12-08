<div align="center">
    
# People-Pulse📊📈
People Pulse is an HR analytics project analyzing1,470 employees to explore the relationships between training,education,experience, satisfaction, work-life balance, and performance. Using SQL, Python, Excel, Power Query, DAX, and Power BI, we will create an interactive dashboard with KPIs, workforce insights, segmentation, and actionable findings.

### Excel . Power BI . Prezi . Power Point
 </div>

![image alt](https://github.com/ranaaskar2008-hash/People-Pulse/blob/2b1656bf23ea017f66223020c2d44b3b96b1d76e/infographic.jpeg)

---
# 📂Project Resources

| Resource | Link |
|---|---|
| Google Drive Folder | [Open Project Files](https://drive.google.com/drive/folders/1iOcOm-y572f2N3wVo78Q6O3ZRq1CvXkC?usp=drive_link)

 ---
 
# 👥 Team Members & Responsibilities

| Team Member | Role |
|---|---|
| ⭐️Rana Mohamad Askar | Team Leader, Presentation, Project Coordination, Supporting All Project Phases & Dashboard Design|
| ⭐️ Rawan hani mariee | Dashboard Visualization & Dashboard Development |
| ⭐️ Aya sobh galal |  Dashboard Visualization & Dashboard Development  |
| ⭐️Habiba Ahmed Mohamed | DAX Measures & Calculations  |
| ⭐️Farah Mohamed Ahmed |Data Cleaning, Data Preparation, Data Storage & Data Modeling|
---
  # 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| Excel | Data storage and organization |
| Power BI | Data cleaning, transformation, analysis, and dashboards |
| Adobe Photoshop | Editing icons and dashboard assets |
| PowerPoint & Prezi | Presentation & Storytelling |
---
# KPIs
  # Overview
  
⚫TOTAL EMPLOYEES

⚫ATTRITION COUNT

⚫ATTRITION RATE %

⚫AVERAGE AGE

⚫AVERAGE SALARY

# Workplace Demographics & profile

⚫Avg Distance From Home

⚫Overtime Employees %

⚫Attrition Rate %

# Attrition 

⚫Avg Years at Company - Stayed

⚫Attrition Rate % - No OverTime

⚫Avg Age - Left

⚫Attrition Rate % - OverTime

⚫Avg Years at Company - Left

⚫Top Attrition Job

# Employee Satisfaction & Work-Life

⚫Avg Environment Satisfaction

⚫Avg Job Satisfaction

⚫Avg Relationship Satisfaction

⚫Avg Work Life Balance

# Performance, Training & Development

⚫Avg Manager Rating

⚫Avg Self Rating

⚫Manager Rating Training Benefit %

⚫Self Rating Training Benefit %

⚫Training Participation Rate

# Compensation, Career Growth & Retention

⚫Avg Salary - Female

⚫Avg Salary - Male

⚫Avg Years Since Last Promotion

⚫Avg Years at Company

⚫Gender Pay Gap %

---
## Work Plan
# 🧹 Data Cleaning
The HR data arrived with everything mixed together in a single flat file, so the first step was to inspect it and understand its structure and quality. Each column was then assigned the correct data type, and the first name and last name columns were merged into one Full Name column. The data was checked and confirmed to contain no errors, null values, or duplicate records. Finally, the flat file was split into separate tables, each focused on a single subject: Employee Master, Employee Job, Employee consumption, Employee experience, and PerformanceRating.

---
# 🔗 Data Modeling (1): Structure
The cleaned tables were loaded into Power BI and organized around one central table, Employee Master, which holds one row per employee (1,470 employees). The Employee Job, Employee consumption, and Employee experience tables each connect to it through EmployeeID with a one-to-one relationship, since every employee has exactly one record in each. PerformanceRating holds 6,709 reviews, so it connects to Employee Master with a many-to-one relationship, tying each review to its employee. This design avoids repeating employee details with every review.

---
# 🔗 Data Modeling (2): Lookup Tables
 Ratings, satisfaction scores, and education levels are stored as numeric codes from 1 to 5, which are not meaningful on their own. To fix this, three lookup tables were created: RatingLevel, SatisfiedLevel, and EducationLevel. They were connected to the model with many-to-one relationships on Education, SelfRating, and JobSatisfaction, so reports show readable labels instead of numbers. The remaining rating and satisfaction columns stay numeric from 1 to 5 in the current model.
 ---
 # 📂 DAX Measures & Calculations
 
 To turn the People Pulse HR data into measurable insights, I wrote 27 DAX measures and stored them in a single dedicated table, organized into six folders that follow the report structure. I used CALCULATE to apply filters such as overtime and attrition status, DIVIDE to calculate rates safely, and variables (VAR) to keep complex logic like the top attrition job clear and efficient. These measures answer the key business questions: how many employees leave, who is most likely to leave, how satisfied employees are, whether training improves 
performance, and how pay compares across genders.
---
# 📄 Dashboard Pages

| Page | Description |
|---|---|
| Introduction | Welcomes the viewer with the People Pulse cover, its objectives and key questions, and a button that leads to the dashboard. |
| Overview | Summarizes the workforce with five KPIs, headcount by department and job role, average job satisfaction, and a gender and education table. |
| Workplace Demographics & Profile | Shows employees by gender, ethnicity, marital status and age group, plus distance from home, overtime and attrition. |
| Attrition | Shows employee attrition and the roles most affected |
| Employee Satisfaction & Work-Life | Shows employee satisfaction and work-life balance |
| Compensation, Career Growth & Retention | Shows salaries, promotions, and employee retention. |
| Performance, Training & Development | Shows employee performance and training opportunities. |

---

# ✨ Dashboard Features

✔️ Interactive Filters & Slicers  
✔️ conditional formatting
✔️ Interactive Navigation  
✔️ KPI Cards  
✔️ Tooltips for Important Charts 
---
# 📖 Presentation & Storytelling

The final presentation was created using **PowerPoint** and focused on:

- Problem Explanation
- Key Insights
- Dashboard Storytelling
- Forecasting Results
- Recommendations

---
# 👨‍🏫 Instructor
### ENG. Mohamed Assem
 ---
# ⏳ Project Timeline

| Phase | Duration |
|---|---|
| 📥 Data Collection | 2 Days |
| 🔍 Understanding the Data | 3 Days |
| 🧹 Data Cleaning, Preparation & Merging | 3 Days |
| 📊 DAX Measures & Calculations | 4 Days |
| 🎨 Dashboard Design & Development | 1 Week |
| 📖 Presentation & Storytelling | 2 Days |

---

# 🚀 Total Project Duration

## Approximately 21 Days

---
 
 # 📌 Final Outcome

The project successfully transformed raw governmental accident reports into a complete analytical solution that includes:

- ✅ Clean and structured datasets
- ✅ Interactive Power BI dashboards
- ✅ Professional storytelling presentation
 ---
# ⭐ Project Status

## ✅ Completed Successfully
