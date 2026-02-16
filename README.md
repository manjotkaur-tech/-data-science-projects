📊 Website Performance Analysis Project
📌 Project Overview

This project focuses on analyzing website performance data to understand user behavior, traffic patterns, and engagement metrics.

The dataset contains detailed session-level information including:

Users

Sessions

Engaged Sessions

Engagement Rate

Events Per Session

Event Count

Traffic Channel

Date & Hour

The main goal of this project is to extract meaningful insights from raw website data and visualize performance trends using Python.

🛠️ Tech Stack Used

Python 🐍

Pandas

NumPy

Matplotlib

Seaborn

📂 Dataset Information

The dataset includes 3,182 rows and contains the following cleaned columns:

Column Name	Description
channel group	Traffic source (Direct, Organic Social, etc.)
DateHour	Date and Hour of session
Users	Number of users
Sessions	Total sessions
Engaged sessions	Sessions with engagement
Average engagement time per session	Avg time spent per session
Engaged sessions per user	Engagement per user ratio
Events per session	Events triggered per session
Engagement rate	Engagement percentage
Event count	Total events
Hour	Extracted hour from DateTime
🧹 Data Cleaning Process

✔ Converted first row into column headers
✔ Removed duplicate header row
✔ Renamed columns properly
✔ Converted DateHour column to datetime format
✔ Converted numeric columns from object to numeric
✔ Extracted Hour column for time-based analysis

📊 Exploratory Data Analysis (EDA)
1️⃣ Sessions & Users Over Time

Analyzed website traffic trends over time.

Identified peak traffic days and patterns.

2️⃣ Total Users by Channel

Compared traffic sources.

Identified which channel drives the most users.

3️⃣ Average Engagement Time by Channel

Measured user quality per channel.

Found which channel keeps users longer on the website.

4️⃣ Engagement Rate Distribution

Visualized engagement consistency across channels.

Used boxplot to understand spread and outliers.

5️⃣ Engaged vs Non-Engaged Sessions

Compared active vs passive sessions.

Helped evaluate traffic quality.

6️⃣ Traffic by Hour & Channel (Heatmap)

Identified peak traffic hours.

Observed how different channels perform throughout the day.

📈 Key Insights

Direct traffic generates high session volume.

Organic Social shows competitive engagement performance.

Engagement rate averages around 50%.

Peak traffic occurs during evening hours.

Some extreme values in engagement time suggest potential outliers.

📌 How to Run This Project

Clone the repository

git clone <your-repo-link>

Install required libraries

pip install pandas numpy matplotlib seaborn

Run the Jupyter Notebook

🚀 Project Purpose

This project demonstrates:

Data Cleaning Skills

Exploratory Data Analysis

Data Visualization

Real-world Web Analytics Interpretation

Business Insight Generation

