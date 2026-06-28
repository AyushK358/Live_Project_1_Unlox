# Live_Project_1_Unlox
#  Bangalore Tech Salary Decoder (2024)

**Author:** Ayush Gharde  
**Project Type:** 2-Hour Industry Sprint (The Unlox Academy)  
**Tech Stack:** Python, Pandas, NumPy, Jupyter Notebook / Google Colab  

##  Project Overview
This project transforms a raw, synthetic HR dataset of 1,015 Bengaluru tech professionals into a clean, actionable salary-intelligence report. The goal was to move beyond generic salary aggregators and use programmatic data analysis to uncover the real drivers of compensation in the 2024 tech market, specifically analyzing role variants, skill premiums, company types, and experience curves.

##  Key Technical Implementations
This project was built with strict data-cleaning parameters and statistical rigor:
* **Custom Data Standardization:** Handled messy string variants for roles (e.g., mapping 'Backend Dev', 'BE', 'SDE-Backend' to a single canonical 'SDE Backend' label) without relying on generic external libraries.
* **Native String Parsing:** Built a custom parser to convert complex string CTC values (e.g., `3,360,000`, `41.4 LPA`, `₹10.0 LPA`) into clean floating-point numbers entirely without the use of Regex.
* **Statistical Cohort Filtering:** When calculating the "most underpaid professionals," the code dynamically groups individuals by Role + Company Type + Experience Band and drops any cohort with fewer than 10 members to prevent statistical distortion from outliers.
* **Automated ASCII Dashboarding:** Generated a dynamically aligned, printed terminal report summarizing the findings.

##  Key Insights Uncovered

The skill multiplier:- learning system design is very useful, commanding 21% premium. Aspirants can prioritize it.

The unicorn ceiling:- Unicorns pay a baseline median of 27.4 LPA.

The Experience Jump:- There is a steep Salary increase for SDE backend Between 0-1 year mark(11.6 LPA) and 2-3 year mark(19.8 LPA)

##  How to Run the Project
1. Clone this repository or download the files.
2. Open `LiveProject_Salary_Decoder_Ayush.ipynb` in **Google Colab** or a local **Jupyter Notebook** environment.
3. Ensure the `bangalore_tech_salaries.csv` dataset is uploaded to your working directory.
4. Select **"Run All"** to execute the pipeline sequentially from data loading to final ASCII report generation. 

##  File Structure
* `LiveProject_Salary_Decoder_Ayush.ipynb`: The main execution notebook.
* `bangalore_tech_salaries.csv`: The synthetic 2024 HR dataset (1,015 records).
* `README.md`: Project documentation.
