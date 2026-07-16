#  Data Cleaning Automation

##  Overview
This project automates the data cleaning process using Python. It cleans a marketing campaign dataset by handling missing values, transforming data, encoding categorical features, and preparing the dataset for further analysis or machine learning.



##  Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn (LabelEncoder)
- Google Colab



##  Dataset
- **Name:** Marketing Campaign Dataset
- **Source:** Kaggle
- **File:** `marketing_campaign.csv`
- **Format:** CSV (Tab-separated)



##  Project Description
This project performs an automated data cleaning pipeline on a marketing campaign dataset. The notebook:
- Loads the dataset
- Checks for missing values
- Generates descriptive statistics
- Handles missing data
- Performs feature engineering
- Encodes categorical variables
- Prepares the dataset for analysis and machine learning



##  Data Cleaning Steps
- Imported the dataset using Pandas
- Checked dataset information and missing values
- Generated summary statistics
- Filled missing **Income** values using the median
- Converted **Year_Birth** into **Age**
- Extracted **Joining_Year** from **Dt_Customer**
- Removed unnecessary columns
- Encoded categorical columns:
  - Education
  - Marital_Status
- Verified that no missing values remain



##  Visualization
- Customer Campaign Response Distribution (Pie Chart)




##  How to Run
1. Open the notebook in **Google Colab**.
2. Upload the `marketing_campaign.csv` dataset.
3. Install the required libraries (if needed).
4. Run all cells sequentially.
5. The cleaned dataset will be ready for analysis or machine learning.





##  Author
**Lanke Yamini**
