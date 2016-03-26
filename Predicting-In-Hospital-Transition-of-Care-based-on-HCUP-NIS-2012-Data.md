Data Preparation

The HCUP National In-Patient Sample dataset comprised of 7295289 patient details, split into 4 files- patient, hospital, comorbidity and shared in password protected .asc format. The first step in data preparation was converting the data into pipe delimited format and loading into a local database (postgres SQL). Fact_patient table was the primary table holding the patient data which key_nis as the primary key. The Fact_patient table contains different diagnosis (max 25), procedures(max 15) for each patients. This data is pivoted down to the dim_icd table where icd_code indicates the various diagnosis/procedures.
Owing to the huge volume of data, major hurdles faced and the actions taken in data preparation can be summarized as follows:
1.	Pivoting the diagnosis and procedures: As per the dataset, a patient can have a maximum of 25 diagnosis and 6 procedures. This data had to be rolled up and pivoted to make the analysis efficient. Hence the diagnosis were rolled up based on the hcc codes and the procedure were rolled up based on the ccs codes. The mappings for both of them are added in the Appendix 1, additional datasets. Hence there were totally 64 HCC groupings for around more than 3000 diagnosis codes and 235 CCS procedure groupings. This data along with the comorbidity codes is pivoted up using feature hashing(Dummy coding). 
2.	Structuring the data: The next process was to create a master dataset where each row represents a join of data from the four files at a patient level. This contained patient level data from the fact_patient table joined with the hospital dimensions and hcc, procedures and comorbidity groupings detailed in point 1. The master table contained 399 columns of 7295289 records.  
3.	Sampling the data: Due to the huge data volume and hardware resource inadequacies, we took a random sample of 50000 records from the above described master dataset.

FORECAST THE VARIOUS DISPOSITION SCENARIOS / IN TRANSITION CARE UNITS FOR PATIENTS

MODEL SUMMARY
Choice of Algorithm - Naïve Bayes
Implementation Language - R
Feature Selection method - Chi Squared Feature Selection
Size of Training dataset - 36000
Size of Validation dataset - 4000
Size of Test Dataset - 10000
Class Label - Dispuniform
Key Features Identified - died, tran_out, drg, procccs_216, hcc_79, chronic_cond_indicator, aprdrg_risk_mortality, comorb_htn_c, procccs_54, aprdrg_severity, comorb_lytes, hcc_80, hcc_47, comorb_chf, age, hcc_111, ndx, hcc_21, comorb_renlfail, age_neonate
Model Accuracy - 81.38%

Handling Missing Values:

We followed simple imputation strategies as imputing continuous values by their mean and factor variables by the highest frequent factor.  The below plot ensures that all missing values were handled in the dataset.

Feature Selection:  Chi squared feature selection was chosen as the feature selection model as it is can be applied to categorical data to asses how likely that the observed difference between the sets aroused by chance. If also assess whether the paired observations on two variables are independent of each other. Hence this is considered as the one of the most appropriate choice of feature selection for Naïve bayes as naïve bayes underlies on the independent assumption. The attribute importance cut off was taken to be 0.19.

Splitting the dataset: The dataset was split into Training, Validation and Test partitions. The training and validation together consisted on 80% of the dataset and Test was 20%. From the training and validation partition, 90% followed the training partition and 10% fell into validation set.
Implementation Overview:
Choice of programming language: R
External libraries used: VIM, Hmisc, VIM, FSelector, e1071, caret

Model Statistics and Summary:







