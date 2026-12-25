# AI & Machine Learning Internship | Week 01 Advanced Data Analysis

**A practical exploration of student academic performance using Python, statistical analysis, and data-driven techniques.**

This repository contains my Week 1 internship work, focused on developing practical skills in data analysis and exploratory data analysis (EDA). The project uses the Student Performance Dataset to investigate academic trends, identify statistical patterns, compare analytical methods, and extract meaningful insights.

**Internship:** AI & Machine Learning Internship  
**Institution:** Quaid-e-Awam University of Engineering, Science & Technology (QUEST), Nawabshah  
**Intern:** Muhammad Ali  
**Degree Program:** BS Artificial Intelligence  
**GitHub:** [mraly-eng](https://github.com/mraly-eng)

---

## Project Overview

The primary objective of Week 1 is to strengthen my understanding of data analysis through practical implementation rather than theoretical learning alone.

For Task 01, I performed an advanced exploratory analysis of student academic records, focusing on grade distribution, subject performance, statistical relationships, and grade progression.

The analysis was implemented using Python in Google Colab and organized into a Jupyter Notebook for reproducibility.

## Task 01 — Advanced Exploratory Data Analysis

<kbd>COMPLETED</kbd>

**Notebook:** `Task01_Advanced_EDA.ipynb`

### Analysis Performed

| Area | Work Completed |
|---|---|
| Dataset Inspection | Examined dataset structure, dimensions, data types, and descriptive statistics |
| Data Dictionary | Created a reusable profiling function to document variables |
| Skewness & Kurtosis | Measured distribution characteristics and identified the three most skewed features |
| Grouped Analysis | Compared average final grades across selected student categories |
| Pivot Analysis | Investigated the relationship between study time, past failures, and final grades |
| Pass/Fail Analysis | Examined higher-education aspirations against passing performance |
| Correlation Analysis | Compared Pearson and Spearman correlations with final grades |
| Grade Progression | Analyzed changes between first-period and final grades |
| Performance Benchmarking | Compared NumPy vectorization with a traditional Python loop |

### Key Findings

The dataset contains **395 student records and 33 features**.

Grade progression analysis identified the following distribution:

| Grade Trend | Students |
|---|---:|
| Improving | 143 |
| Stable | 93 |
| Declining | 159 |
| **Total** | **395** |

**Performance Comparison**

The NumPy-based vectorized implementation was benchmarked against a Python loop for grade-trend classification.

| Method | Average Execution Time |
|---|---:|
| NumPy Vectorization | Approximately 99 µs |
| Python Loop | Approximately 111 µs |
| Observed Speed-up | Approximately 1.12× |

*Execution times are approximate benchmark results and may vary depending on the runtime environment.*

### Research Hypotheses

The following hypotheses were identified for further investigation in upcoming tasks:

1. Students with more study time may achieve higher final grades.
2. Previous academic failures may be associated with lower final performance.
3. Students who intend to pursue higher education may demonstrate different academic performance patterns.

---

## Dataset Information

**Dataset:** Student Performance Dataset  
**File:** `student-mat.csv`  
**Records:** 395  
**Features:** 33  
**Target Variable:** `G3` — Final Grade

The dataset contains student demographic, family, educational, social, and academic information.

Selected academic variables include:

- `G1` — First-period grade
- `G2` — Second-period grade
- `G3` — Final grade
- `studytime` — Weekly study time
- `failures` — Number of past class failures
- `higher` — Intention to pursue higher education

The dataset is used for educational analysis and statistical exploration.

---

## Technology Stack

| Technology | Application |
|---|---|
| Python | Core programming language |
| Pandas | Data manipulation and analysis |
| NumPy | Numerical computing and vectorization |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| SciPy | Scientific and statistical computing |
| Jupyter Notebook | Interactive analysis |
| Google Colab | Cloud-based notebook execution |
| Git & GitHub | Version control and project management |

---

## Repository Structure

```text
AIML_Internship_MuhammadAli/
│
└── Week1_Data_Analysis/
    │
    ├── README.md
    ├── requirements.txt
    ├── Task01_Advanced_EDA.ipynb
    ├── EDA_Analysis_Results.zip
    │
    └── screenshots/
        ├── 01_Dataset_Overview.png
        ├── 02_Skewness_Analysis.png
        ├── 03_Correlation_Analysis.png
        ├── 04_Grade_Progression.png
        └── 05_Performance_Comparison.png
```

---

## Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/mraly-eng/AIML_Internship_MuhammadAli.git
```

### 2. Navigate to the Project Folder

```bash
cd AIML_Internship_MuhammadAli/Week1_Data_Analysis
```

### 3. Create a Virtual Environment

```bash
python -m venv .venv
```

### 4. Activate the Environment (Windows)

```powershell
.venv\Scripts\activate
```

### 5. Install Dependencies

```bash
pip install -r requirements.txt
```

### 6. Run the Notebook

Open `Task01_Advanced_EDA.ipynb` using Jupyter Notebook or upload it to Google Colab.

Make sure `student-mat.csv` is available in the notebook's working directory before executing the analysis.

---

## Internship Progress

| Task | Description | Status |
|---|---|---|
| Task 01 | Advanced Exploratory Data Analysis | Completed |
| Task 02 | Data Cleaning and Preparation | Completed |
| Task 03 | Statistical Analysis and Hypothesis Testing | Completed |
| Task 04 | Feature Engineering and Machine Learning Preparation | Completed |

*Progress will be updated as each task is completed.*

---

## Project Deliverables

- Executable Jupyter Notebook
- Data dictionary and statistical analysis outputs
- Grouped and pivot-table analysis
- Pearson and Spearman correlation results
- Grade progression analysis
- NumPy vs Python performance comparison
- Screenshots of important analytical outputs
- Exported analysis results in ZIP format

---

## Learning Objectives

Through this internship, I aim to strengthen my practical understanding of:

- Data exploration and statistical reasoning
- Data cleaning and preprocessing
- Numerical computing with NumPy
- Data manipulation using Pandas
- Statistical relationships and hypothesis testing
- Feature engineering
- Machine learning fundamentals
- Reproducible analytical workflows

---

## Connect

**Muhammad Ali**  
BS Artificial Intelligence | QUEST Nawabshah

- GitHub: [github.com/mraly-eng](https://github.com/mraly-eng)
- LinkedIn: [linkedin.com/in/mraly-eng](https://www.linkedin.com/in/mraly-eng)

---

**Building practical skills through data, experimentation, and continuous learning.**

*AI & Machine Learning Internship — Week 01 | December 2026*
