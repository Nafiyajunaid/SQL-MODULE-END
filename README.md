# SQL-MODULE-END
USE ecomm;

➢ Handle outliers in the 'WarehouseToHome' column by deleting rows where the
values are greater than 100.
DELETE FROM customer_churn
WHERE WarehouseToHome > 100;

Dealing with Inconsistencies:
UPDATE customer_churn
SET PreferredLoginDevice = 'Mobile Phone'
WHERE PreferredLoginDevice = 'Phone';

UPDATE customer_churn
SET PreferedOrderCat = 'Mobile Phone'
WHERE PreferedOrderCat = 'Mobile';

UPDATE customer_churn
SET PreferredPaymentMode = 'Cash on Delivery'
WHERE PreferredPaymentMode = 'COD';

UPDATE customer_churn
SET PreferredPaymentMode = 'Credit Card'
WHERE PreferredPaymentMode = 'CC';


Column Renaming:
➢ Rename the column "PreferedOrderCat" to "PreferredOrderCat".

ALTER TABLE customer_churn
RENAME COLUMN PreferedOrderCat TO PreferredOrderCat;

➢ Rename the column "HourSpendOnApp" to "HoursSpentOnApp".
ALTER TABLE customer_churn
RENAME COLUMN HourSpendOnApp TO HoursSpentOnApp;

Creating New Columns:
➢ Create a new column named ‘ComplaintReceived’ with values "Yes" if the
corresponding value in the ‘Complain’ is 1, and "No" otherwise.
ALTER TABLE customer_churn
ADD ComplaintReceived VARCHAR(10);

UPDATE customer_churn
SET ComplaintReceived =
CASE
WHEN Complain = 1 THEN 'Yes'
ELSE 'No'
END;

➢ Create a new column named 'ChurnStatus'. Set its value to “Churned” if the
corresponding value in the 'Churn' column is 1, else assign “Active”.
ALTER TABLE customer_churn
ADD ChurnStatus VARCHAR(20);

UPDATE customer_churn
SET ChurnStatus =
CASE
WHEN Churn = 1 THEN 'Churned'
ELSE 'Active'
END;

Column Dropping:
➢ Drop the columns "Churn" and "Complain" from the table.
ALTER TABLE customer_churn
DROP COLUMN Churn,
DROP COLUMN Complain;

Data Exploration and Analysis: 
➢ Retrieve the count of churned and active customers from the dataset.
SELECT ChurnStatus, COUNT(*) AS CustomerCount
FROM customer_churn GROUP BY ChurnStatus;

➢ Display the average tenure and total cashback amount of customers who
churned.
SELECT AVG(Tenure) AS AverageTenure, SUM(CashbackAmount) AS TotalCashback
FROM customer_churn
WHERE ChurnStatus = 'Churned';


➢ Determine the percentage of churned customers who complained.
SELECT
    ROUND(
        SUM(CASE WHEN ComplaintReceived = 'Yes' THEN 1 ELSE 0 END)
        * 100.0 / COUNT(*), 2
    ) AS ComplaintPercentage
FROM customer_churn
WHERE ChurnStatus = 'Churned';

➢ Identify the city tier with the highest number of churned customers whose
preferred order category is Laptop & Accessory.
SELECT CityTier, COUNT(*) AS CustomerCount
FROM customer_churn
WHERE ChurnStatus = 'Churned'
AND PreferredOrderCat = 'Laptop & Accessory'
GROUP BY CityTier
ORDER BY CustomerCount DESC
LIMIT 1;

➢ Identify the most preferred payment mode among active customers.
SELECT PreferredPaymentMode, COUNT(*) AS CustomerCount
FROM customer_churn
WHERE ChurnStatus = 'Active'
GROUP BY PreferredPaymentMode
ORDER BY CustomerCount DESC
LIMIT 1;

➢ Calculate the total order amount hike from last year for customers who are single
and prefer mobile phones for ordering.
SELECT SUM(OrderAmountHikeFromlastYear) AS TotalOrderAmountHike
FROM customer_churn
WHERE MaritalStatus = 'Single'
AND PreferredOrderCat = 'Mobile Phone';

➢ Find the average number of devices registered among customers who used UPI as
their preferred payment mode.
SELECT AVG(NumberOfDeviceRegistered) AS AverageDevices
FROM customer_churn
WHERE PreferredPaymentMode = 'UPI';

➢ Determine the city tier with the highest number of customers.
SELECT CityTier, COUNT(*) AS CustomerCount
FROM customer_churn
GROUP BY CityTier
ORDER BY CustomerCount DESC
LIMIT 1;

➢ Identify the gender that utilized the highest number of coupons.
SELECT Gender, SUM(CouponUsed) AS TotalCouponsUsed
FROM customer_churn
GROUP BY Gender
ORDER BY TotalCouponsUsed DESC
LIMIT 1;

➢ List the number of customers and the maximum hours spent on the app in each
preferred order category.
SELECT PreferredOrderCat, COUNT(*) AS CustomerCount, MAX(HoursSpentOnApp) AS MaximumHoursSpent
FROM customer_churn
GROUP BY PreferredOrderCat;

➢ Calculate the total order count for customers who prefer using credit cards and
have the maximum satisfaction score.
SELECT SUM(OrderCount) AS TotalOrderCount
FROM customer_churn
WHERE PreferredPaymentMode = 'Credit Card'
AND SatisfactionScore = (SELECT MAX(SatisfactionScore)
FROM customer_churn);

➢ What is the average satisfaction score of customers who have complained?
SELECT AVG(SatisfactionScore) AS AverageSatisfactionScore
FROM customer_churn
WHERE ComplaintReceived = 'Yes';

➢ List the preferred order category among customers who used more than 5
coupons.
SELECT DISTINCT PreferredOrderCat
FROM customer_churn
WHERE CouponUsed > 5;

List the top 3 preferred order categories with the highest average cashback
amount.
SELECT PreferredOrderCat, AVG(CashbackAmount) AS AverageCashback
FROM customer_churn
GROUP BY PreferredOrderCat
ORDER BY AverageCashback DESC
LIMIT 3;

Find the preferred payment modes of customers whose average tenure is 10
months and have placed more than 500 orders.
SELECT PreferredPaymentMode
FROM customer_churn
GROUP BY PreferredPaymentMode
HAVING AVG(Tenure) = 10
AND SUM(OrderCount) > 500;

➢ Categorize customers based on their distance from the warehouse to home such
as 'Very Close Distance' for distances <=5km, 'Close Distance' for <=10km,
'Moderate Distance' for <=15km, and 'Far Distance' for >15km. Then, display the
churn status breakdown for each distance category.
SELECT CASE
WHEN WarehouseToHome <= 5 THEN 'Very Close Distance'
WHEN WarehouseToHome <= 10 THEN 'Close Distance'
WHEN WarehouseToHome <= 15 THEN 'Moderate Distance'
ELSE 'Far Distance'
END AS DistanceCategory,ChurnStatus,COUNT(*) AS CustomerCount
FROM customer_churn
GROUP BY DistanceCategory, ChurnStatus
ORDER BY DistanceCategory;

➢ List the customer’s order details who are married, live in City Tier-1, and their
order counts are more than the average number of orders placed by all
customers.
SELECT *
FROM customer_churn
WHERE MaritalStatus = 'Married'
AND CityTier = 1
AND OrderCount > (
SELECT AVG(OrderCount)
FROM customer_churn);

CREATE TABLE customer_returns (
ReturnID INT PRIMARY KEY,
CustomerID INT,
ReturnDate DATE,
RefundAmount DECIMAL(10,2)
);

➢ a) Create a ‘customer_returns’ table in the ‘ecomm’ database and insert the
following data:
INSERT INTO customer_returns
(ReturnID, CustomerID, ReturnDate, RefundAmount)
VALUES
(1001, 50022, '2023-01-01', 2130),
(1002, 50316, '2023-01-23', 2000),
(1003, 51099, '2023-02-14', 2290),
(1004, 52321, '2023-03-08', 2510),
(1005, 52928, '2023-03-20', 3000),
(1006, 53749, '2023-04-17', 1740),
(1007, 54206, '2023-04-21', 3250),
(1008, 54838, '2023-04-30', 1990);

b) Display the return details along with the customer details of those who have
churned and have made complaints.
SELECT cr.ReturnID,cr.CustomerID,cr.ReturnDate,cr.RefundAmount,cc.*
FROM customer_returns cr
INNER JOIN customer_churn cc
ON cr.CustomerID = cc.CustomerID
WHERE cc.ChurnStatus = 'Churned'
AND cc.ComplaintReceived = 'Yes';
