# Tips & Tricks


## 1. **CHAR_LENGTH vs LENGTH()**

*CHAR_LENGTH()* is a function that returns the number of characters in a string. It counts each character equally, regardless of whether it's a single-byte character or a multi-byte character. This function is useful when you want to know the number of characters in a string, especially in languages where characters may consist of multiple bytes, such as UTF-8.

*LENGTH()* is a function that returns the length of a string in bytes.
For single-byte character sets like Latin1, LENGTH() returns the same value as CHAR_LENGTH().

Example:

```
SELECT CHAR_LENGTH('šMoneyšš');
// Outputs: 7

SELECT LENGTH('šMoneyš');
//Outputs: 9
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