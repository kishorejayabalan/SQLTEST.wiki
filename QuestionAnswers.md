
## Question 1: Given some sample data, write a program to answer the following: click here to access the required data set

On Shopify, we have exactly 100 sneaker shops, and each of these shops sells only one model of shoe. We want to do some analysis of the average order value (AOV). When we look at orders data over a 30 day window, we naively calculate an AOV of $3145.13. Given that we know these shops are selling sneakers, a relatively affordable item, something seems wrong with our analysis. 

Think about what could be going wrong with our calculation. Think about a better way to evaluate this data. 
**The sale or retail price is assumed based on the given dataset.**

What metric would you report for this dataset?
**Average orders per month for each store**

What is its value?
**The value is 3145 average orders (average was 3145.128)**


## Question 2: For this question, you’ll need to use SQL. Follow this link to access the data set required for the challenge. Please use queries to answer the following questions. Paste your queries along with your final numerical answers below.

How many orders were shipped by Speedy Express in total?

**Query**
**SELECT t1.ShipperID,count(t2.OrderID) as 'TotalOrders' FROM [Shippers] t1 JOIN [Orders] t2 ON t1.ShipperID = t2.ShipperID**
**WHERE t1.ShipperID = 1**
**GROUP BY t1.ShipperID**

**Query Result: 54**

What is the last name of the employee with the most orders?
	
**Query**
**Select LastName from Employees **
**where EmployeeID = (select EmployeeID from **
**(Select EmployeeID, count(OrderID) **
**from Orders group by EmployeeID **
**order by count(EmployeeID) desc))**

**Query Result:**

**LastName: Peacock**

What product was ordered the most by customers in Germany?
	
**Query**

**SELECT ProductName From Products**
**WHERE ProductID = (**
**SELECT ProductID FROM (SELECT t3.ProductID, t3.ProductName, count(*) FROM [Orders] t1**
**JOIN [OrderDetails] t2 ON t1.OrderID = t2.OrderID**
**JOIN [Customers] t2 ON t1.CustomerID = t2.CustomerID**
**JOIN [Products] t3 ON t3.ProductID = t2.ProductID**
**WHERE t2.Country = 'Germany'**
**GROUP BY t3.ProductID, t3.ProductName**
**ORDER BY 3 DESC))**

**Query Result:**

**ProductName : Gorgonzola Telino**
