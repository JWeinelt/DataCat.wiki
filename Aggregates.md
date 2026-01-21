## Aggregates

In SQL, **aggregate functions** allow you to **summarize or calculate values across multiple rows**. Instead of looking at each row individually, aggregates give you one result from many rows.

### Common aggregate functions

| Function | Description |
|----------|-------------|
| `COUNT()` | Counts the number of rows |
| `SUM()`   | Adds up numeric values |
| `AVG()`   | Calculates the average of numeric values |
| `MIN()`   | Returns the smallest value |
| `MAX()`   | Returns the largest value |

### Example table

| Name     | Age | Salary |
|----------|-----|--------|
| John     | 43  | 5000   |
| Alice    | 25  | 4000   |
| Max      | 27  | 4500   |

### COUNT

```SQL
SELECT COUNT(*) FROM employees;
```

Returns the total number of rows in the `employees` table.

### SUM

```SQL
SELECT SUM(Salary) FROM employees;
```

Returns the total salary of all employees (5000 + 4000 + 4500 = 13,500).

### AVG

```SQL
SELECT AVG(Age) FROM employees;
```

Returns the average age (43 + 25 + 27) / 3 = 31.67.

### MIN / MAX

```SQL
SELECT MIN(Salary), MAX(Salary) FROM employees;
```

Returns the smallest salary (`4000`) and the largest salary (`5000`).

### Using aggregates with conditions

You can filter rows before aggregating with `WHERE`:

```SQL
SELECT SUM(Salary)
FROM employees
WHERE Age > 30;
```

Only includes employees older than 30.

### GROUP BY

To get aggregates **per category**, use `GROUP BY`:

```SQL
SELECT Department, COUNT(*)
FROM employees
GROUP BY Department;
```

This counts how many employees are in each department.

> [!TIP]
> Aggregate functions are often combined with `HAVING` to filter **after aggregation**.  
> Example: count departments with more than 5 employees:
>
> ```SQL
> SELECT Department, COUNT(*)
> FROM employees
> GROUP BY Department
> HAVING COUNT(*) > 5;
> ```
