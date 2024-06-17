# Stored Procedure VS Functions
![image](https://github.com/sidharth-sid/CheatCode/assets/43243364/04899461-57a0-4d01-9248-f01734d523e4)
```
CREATE FUNCTION GetEmployeeAge(birth_date DATE) RETURNS INT
BEGIN
    DECLARE age INT;
    SET age = TIMESTAMPDIFF(YEAR, birth_date, CURDATE());
    RETURN age;
END;
```
# Stored Procedure VS Views
![image](https://github.com/sidharth-sid/CheatCode/assets/43243364/c0365ee2-2adb-400a-ad90-9dd8ba04a687)
```
CREATE VIEW EmployeeDetails AS
SELECT 
    employees.id, 
    employees.name, 
    departments.department_name
FROM 
    employees
JOIN 
    departments ON employees.department_id = departments.id;
```

```
CREATE PROCEDURE del_all(IN `userId` varchar(200))
BEGIN
    DELETE FROM neo_profile.profile WHERE user_id=userId;
    DELETE FROM neo_profile.user WHERE user_id=userId;
END 

```

# Tips & Tricks


## 1. **CHAR_LENGTH vs LENGTH()**

*CHAR_LENGTH()* is a function that returns the number of characters in a string. It counts each character equally, regardless of whether it's a single-byte character or a multi-byte character. This function is useful when you want to know the number of characters in a string, especially in languages where characters may consist of multiple bytes, such as UTF-8.

*LENGTH()* is a function that returns the length of a string in bytes.
For single-byte character sets like Latin1, LENGTH() returns the same value as CHAR_LENGTH().

Example:

```
SELECT CHAR_LENGTH('München');
// Outputs: 7

SELECT LENGTH('München');
//Outputs: 8
```

## 2. MySQL's **EXPLAIN** statement.
It is a powerful tool for analyzing and optimizing query performance.
When you prefix a SELECT statement with EXPLAIN, MySQL provides information about how it plans to execute the query, including details about the query execution plan, indexes used, and the order in which tables are accessed.
* select_type:  type of select query being executed. Common values include *SIMPLE* (a simple select without subqueries or unions), *PRIMARY* (the outermost query in a subquery), *SUBQUERY* (a subquery in the select list or WHERE clause), *UNION*, etc.
* type: The type of access method used for reading rows. This column provides insight into how MySQL is accessing the data, whether it uses indexes, performing full table scans, etc. Common values include *const* (a constant table with a single row), *ref* (using a non-unique index), *range* (using an index to retrieve a range of rows), *index* (scanning the entire index), *ALL* (a full table scan), etc.
* possible_keys: This column *lists the indexes* that MySQL could use to optimize the query. However, just because an index is listed here doesn't mean MySQL will use it.
* key: The index used by MySQL for this particular query execution. If this column is NULL, no index was used.
* rows: The estimated number of rows MySQL needs to examine to execute the query.

## 3. **MySQL usually uses one index per table in a given query**

While MySQL supports multiple indexes on a table, it generally chooses to use only one index per table in a given query. This is because using multiple indexes can sometimes be less efficient due to additional overhead. Instead, MySQL's query optimizer analyzes the query and selects the most appropriate index to use based on factors such as the query's conditions and the statistics of the table.

## 4. Use of <> (!=) and IS NULL 
MySQL uses three-valued logic -- TRUE, FALSE and UNKNOWN. Anything compared to NULL evaluates to the third value: UNKNOWN.

Example:
Find the names of the customer that are not referred by the customer with id = 2.
```
+----+------+------------+
| id | name | referee_id |
+----+------+------------+
| 1  | Will | null       |
| 2  | Jane | null       |
| 3  | Alex | 2          |
| 4  | Bill | null       |
| 5  | Zack | 1          |
| 6  | Mark | 2          |
+----+------+------------+
Output: 
+------+
| name |
+------+
| Will |
| Jane |
| Bill |
| Zack |
+------+

SELECT name FROM customer WHERE referee_Id <> 2;
SELECT name FROM customer WHERE referee_Id != 2;
Output: 
+------+
| name |
+------+
| Zack |
+------+
Above both will not select null columns.

SELECT name FROM customer WHERE referee_id <> 2 OR referee_id IS NULL;
SELECT name FROM customer WHERE referee_id != 2 OR referee_id IS NULL;
Use this for the expected output.
```
## 4. USING Clause

Only columns with the same name can be used with USING.If the columns have different names.
```
SELECT *
FROM user
JOIN profile USING (user_id);
```
## 4. NOT EXISTS

In MySQL, the NOT EXISTS clause is used to check for the absence of matching rows in a subquery. It's typically used in conjunction with a correlated subquery to find rows in one table that do not have corresponding rows in another table based on some condition. 
```
SELECT customer_id, COUNT(visit_id) as count_no_trans 
FROM Visits v
WHERE NOT EXISTS (
	SELECT visit_id FROM Transactions t 
	WHERE t.visit_id = v.visit_id
	)
GROUP BY customer_id

Same as 

SELECT customer_id, COUNT(visit_id) as count_no_trans 
FROM Visits
WHERE visit_id NOT IN (
	SELECT visit_id FROM Transactions
	)
GROUP BY customer_id;
```

## 5. Window Functions 
### LEAD() and LAG() 

At many instances, user would like to access data of the previous row or any row before the previous row from the current row.
These functions are particularly useful for calculating differences between neighboring rows, identifying trends, analyzing time series data, and more. 
They provide a powerful tool for working with data that exhibits sequential or temporal relationships. The Lag function uses NULL as the default value for data beyond the partition's scope. The previous value can be returned on the same record without the use of self join making it straightforward to compare. So can be used instead of self-JOIN.
```
SELECT m1.*, (m2.salary - m1.salary) as hike
FROM Employee m1, Employee m2
WHERE DATEDIFF('YEAR', m1.year, m2.year) =1;
```

Syntax:
```
LAG (scalar_expression [, offset [, default ]]) 
    OVER ( [ partition_by_clause ] order_by_clause )
```
```
SELECT *,
    LAG(salary, 1, 'NO DATA') OVER (
	ORDER BY salary ASC) AS previous_salary
FROM Employee;
```
```
SELECT 
    employee_id, 
    year, 
    salary,
    LAG(salary, 1, 'NO DATA') OVER (
	PARTITION BY employee_id 
	ORDER BY year) AS previous_salary
FROM
    Employee;
```
The PARTITION BY clause divides the result set into groups by employee_id. 
### RANK() & DENSE_RANK()
Iused to assign a ranking to rows within a partition of a result set based on specified criteria. However, they differ in how they handle ties (rows with the same values).
The RANK() function assigns a unique rank to each distinct row within a partition of the result set. If multiple rows have the same values and would receive the same rank, the next rank in the sequence is skipped.
```
SELECT
    column1,
    column2,
    RANK() OVER (PARTITION BY partition_column ORDER BY order_column) AS rank
FROM
    table_name;
```

The DENSE_RANK() function also assigns a unique rank to each distinct row within a partition of the result set. However, unlike RANK(), DENSE_RANK() does not skip ranks when there are ties. Instead, it assigns consecutive ranks to tied rows.
```
The DENSE_RANK() function also assigns a unique rank to each distinct row within a partition of the result set. However, unlike RANK(), DENSE_RANK() does not skip ranks when there are ties. Instead, it assigns consecutive ranks to tied rows.
```
## Prepared statements
Prepared statements help prevent SQL injection attacks by separating SQL code from user input. 
* Parameterized Queries: Prepared statements, also known as parameterized queries, allow you to define SQL queries with placeholders for parameters. These placeholders are then replaced with actual values when the query is executed.
* Separation of Code and Data: By using placeholders for input data, prepared statements ensure that user input is treated as data rather than part of the SQL code. This separation prevents attackers from injecting malicious SQL code into the query.
* Automatic Escaping: Prepared statement libraries automatically handle proper escaping of input values, ensuring that special characters are properly sanitized before being incorporated into the query.
* Compilation and Caching: Prepared statements are compiled and cached by the database server, which can improve performance by avoiding repetitive query parsing and optimization.
* No Concatenation: Since user input is provided as separate parameters, there is no need for string concatenation or interpolation in the SQL query, which is a common source of SQL injection vulnerabilities.
