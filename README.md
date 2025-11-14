# Insurance_datas_sql_powerbi
This project demonstrates a comprehensive end-to-end analysis of insurance data using SQL for data exploration, transformation, and aggregation, and Power BI for interactive visualization and reporting.
create database Insurance_datas
use Insurance_datas
create table insurance_datas(
Policynumber VARCHAR(100),
Customer VARCHAR(100),
Gender VARCHAR(100),
Age INT,
Policytype VARCHAR(100),
Premiumamount decimal(10,2),


Coverageamount decimal(10,2),
Claimnumber VARCHAR(100),
Claimamount decimal(10,2),
Claimstatus VARCHAR(100)
)
BULK INSERT Insurance_datas
FROM 'C:\Users\rajis\Downloads\InsuranceData (1).csv'
WITH (
    FIRSTROW = 2,
    FIELDTERMINATOR = ',',
    ROWTERMINATOR = '\n'
)
select * from insurance_datas
SELECT * FROM Insurance_datas WHERE ClaimStatus = 'Rejected' and policytype = 'travel' and gender = 'Female'
select * from insurance_datas where claimstatus = 'settled'  and policytype = 'Health' and gender = 'female'
select * from insurance_datas where claimstatus = 'pending'
select * from insurance_datas where policytype = 'travel'

--Counting the number of records in the table Insurance_datas where the column PremiumAmount has a missing value (NULL).
--Purpose: This helps you identify how many entries do not have a premium amount recorded—useful for data cleaning and completeness checking.
SELECT COUNT(*) FROM Insurance_datas WHERE PremiumAmount IS NULL

--Finding the cumulative premium amount collected or recorded for all insurance policies (or entries) present in the dataset.
--Useful for business reporting, financial analysis, and understanding overall revenue or exposure.
SELECT SUM(PremiumAmount) FROM Insurance_datas

--Groups records by the value in the ClaimStatus column (for example: 'Approved', 'Rejected', 'Pending').
--For each distinct ClaimStatus, counts how many records exist with that status.
--The result is a count of policies or claims for each claim status.
--[Total_amount] is an alias for the count column (some SQL databases require AS Total_amount instead of [Total_amount]
SELECT ClaimStatus, COUNT(*)[Total_amount] FROM Insurance_datas GROUP BY ClaimStatus

--Groups data by PolicyType (for example: ‘Health’, ‘Auto’, ‘Life’).
--Calculates the average value of PremiumAmount for each PolicyType.
--Returns the types of policies and the corresponding average premium paid.
SELECT PolicyType, AVG(PremiumAmount)[Average_amount] FROM Insurance_datas GROUP BY PolicyType

--Calculates the average claim amount (AVG(ClaimAmount)) for all records in the Insurance_datas table
--Filters the data to include only those claims where ClaimStatus is 'Settled'
--The result is a single value showing the average settled claim amount
SELECT AVG(ClaimAmount)[settled_average_amount] FROM Insurance_datas WHERE ClaimStatus = 'Settled'

[POWER BI PROJECT- 2.pdf](https://github.com/user-attachments/files/23542735/POWER.BI.PROJECT-.2.pdf)
[POWER BI PROJECT.pdf](https://github.com/user-attachments/files/23542717/POWER.BI.PROpdfJECT.)
[POWER BI PROJECT- 3.pdf](https://github.com/user-attachments/files/23542746/POWER.BI.PROJECT-.3.pdf)
[POWER BI PROJECT 4.pdf](https://github.com/user-attachments/files/23542747/POWER.BI.PROJECT.4.pdf)



