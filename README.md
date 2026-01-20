Academic Performance Analysis using R

Student Name: SHIMAL AYMAN S

Roll Number: 23BAD112

Tool Used: RStudio (R 4.x)

Libraries: ggplot2, dplyr, tidyr

📌 Objective

To analyze and visualize the internal assessment performance of first-year engineering students across multiple subjects using R. The goal is to identify subject-wise difficulty levels, performance trends across tests, and grade distribution to support academic decision-making.

📂 Dataset Description

File Name: 1.student_performance.csv

The dataset contains student academic records including:

Subject names

Internal Test 1 marks

Internal Test 2 marks

Final grades

This data is used to compute averages and generate visualizations.

🧰 Software & Libraries Used

RStudio

R Programming Language

ggplot2 – for data visualization

dplyr – for data manipulation

tidyr – for reshaping data

⚙️ Steps Performed
1. Load Required Libraries

The necessary R libraries are loaded to enable data manipulation and visualization.

2. Import Dataset

The CSV file is imported using read.csv() and its structure and summary are examined.

3. Data Preprocessing

Calculated the average internal marks from Internal Test 1 and Test 2.

Handled missing values using built-in R functions.

4. Subject-wise Average Analysis (Bar Chart)

Computed average internal marks per subject.

Visualized results using a bar chart to identify comparatively difficult subjects.

5. Performance Trend Analysis (Line Chart)

Compared average marks of Internal Test 1 vs Internal Test 2.

Used a line chart to show improvement or decline across tests for each subject.

6. Grade Distribution Analysis (Pie Chart)

Counted final grades.

Displayed grade proportions using a pie chart with percentage labels.

📊 Visualizations Generated

Bar Chart – Subject-wise Average Internal Marks

Line Chart – Performance Trend Across Internal Tests

Pie Chart – Final Grade Distribution

All charts include proper titles, axis labels, legends, and color coding.

📈 Results & Inference

Subjects with lower average marks indicate higher difficulty levels.

Performance trends help identify improvement or decline between internal tests.

Grade distribution provides an overall view of student academic performance.

✅ Conclusion

This analysis demonstrates how R can be effectively used for educational data analysis and visualization. The generated insights can help institutions improve teaching strategies and academic planning.
