# ITSM-Machine-Learning
Machine Learning-based IT Service Management (ITSM) project for incident priority prediction, incident volume forecasting and automated ticket classification.
# ITSM – Machine Learning Project (PR-0012)

## Project Overview
This project focuses on applying Machine Learning techniques to IT Service Management (ITSM) data. It analyzes historical IT incident records to help organizations improve incident management, predict ticket priorities, and understand incident trends.

The project uses Python, Machine Learning, Data Analysis, and MySQL.

## Business Problem
ABC Tech receives a large number of IT support tickets. Manually analyzing and prioritizing these incidents takes time and can affect service quality.

This project aims to use Machine Learning to support faster and more effective IT incident management.

## Project Objectives
1. **Incident Priority Prediction:** Predict high-priority incidents (Priority 1 and Priority 2).
2. **Incident Volume Forecasting:** Analyze historical incidents and forecast future incident volumes.
3. **Automated Ticket Classification:** Explore automatic ticket tagging and department classification, subject to the availability of suitable target labels.
4. **RFC and Asset Failure Analysis:** Identify data and target requirements for predicting RFC-related risks and possible asset failures.

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- MySQL
- SQLAlchemy
- PyMySQL
- Statsmodels
- Joblib

## Project Structure

```text
ITSM-Machine-Learning-PR0012/
│
├── ITSM_PR0012_Corrected.py
├── requirements.txt
├── README.md
├── outputs/
└── models/
```

## Installation

Clone the repository:

```bash
git clone https://github.com/your-username/ITSM-Machine-Learning-PR0012.git
```

Move into the project folder:

```bash
cd ITSM-Machine-Learning-PR0012
```

Install the required libraries:

```bash
pip install -r requirements.txt
```

## Database Configuration

The project supports MySQL and CSV data sources.

For MySQL, configure the following environment variables:

```text
DB_HOST
DB_USER
DB_PASSWORD
DB_NAME
DB_PORT
ITSM_TABLE
DATA_SOURCE
```

Set `ITSM_TABLE` to the actual table name in your database. Do not assume the table name.

For CSV input, set:

```text
DATA_SOURCE=csv
CSV_PATH=itsm_incidents.csv
```

Never publish database passwords or confidential data on GitHub.

## Run the Project

After configuring the data source, run:

```bash
python ITSM_PR0012_Corrected.py
```

## Expected Outputs
- Incident data analysis
- Data visualizations
- High-priority incident prediction model
- Incident volume forecasting
- Model evaluation results
- Saved model files and output reports

## Machine Learning Approach
The project uses classification techniques for incident priority prediction and time-series analysis for incident volume forecasting.

Model performance is evaluated using appropriate metrics. Features must be selected carefully to avoid data leakage, especially when predicting priority from information that may only become available after ticket triage.

## Future Improvements
- Improve prediction accuracy through feature engineering.
- Add automated department classification when suitable labels are available.
- Develop an RFC risk prediction model when historical RFC outcome labels are available.
- Build a dashboard for monitoring incident trends.

## Author
**B. Somanath**

B.Tech – Computer Science and Engineering (Artificial Intelligence and Machine Learning)

## Project Information
**Domain:** IT Service Management (ITSM)  
