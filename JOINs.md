## JOINs

In SQL, **JOINs** allow you to combine rows from two or more tables based on a related column. This is essential in relational databases, where data is often split across multiple tables to avoid duplication.

### Example tables

**Employees**

| EmployeeID | Name  | DepartmentID |
|------------|-------|--------------|
| 1          | John  | 10           |
| 2          | Alice | 20           |
| 3          | Max   | 10           |

**Departments**

| DepartmentID | DepartmentName |
|--------------|----------------|
| 10           | IT             |
| 20           | Marketing      |

We want to get a list of employees with their department names.

---

### INNER JOIN

Returns only rows where **matching values exist in both tables**.

```

SELECT e.Name, d.DepartmentName
FROM Employees e
INNER JOIN Departments d
ON e.DepartmentID = d.DepartmentID;

```

Result:

| Name  | DepartmentName |
|-------|----------------|
| John  | IT             |
| Alice | Marketing      |
| Max   | IT             |

---

### LEFT JOIN (or LEFT OUTER JOIN)

Returns **all rows from the left table**, and matching rows from the right table. If no match exists, `NULL` is returned.

```SQL
SELECT e.Name, d.DepartmentName
FROM Employees e
LEFT JOIN Departments d
ON e.DepartmentID = d.DepartmentID;
```

If there was an employee without a department, their `DepartmentName` would be `NULL`.

---

### RIGHT JOIN (or RIGHT OUTER JOIN)

Returns **all rows from the right table**, and matching rows from the left table. Non-matching rows from the left table become `NULL`.

```SQL
SELECT e.Name, d.DepartmentName
FROM Employees e
RIGHT JOIN Departments d
ON e.DepartmentID = d.DepartmentID;
```

---

### FULL OUTER JOIN

Returns **all rows from both tables**. If there is no match on either side, the missing columns will be `NULL`.

```SQL
SELECT e.Name, d.DepartmentName
FROM Employees e
FULL OUTER JOIN Departments d
ON e.DepartmentID = d.DepartmentID;
```

> [!TIP] 
> INNER JOIN is the most common. LEFT JOIN is useful when you want to keep all rows from the main table, even if there is no match in the other table. RIGHT JOIN is less common but works similarly from the other side. FULL OUTER JOIN is not supported in all databases (e.g., MySQL requires `UNION` to simulate it).

---

### JOINs with multiple tables

You can chain JOINs to combine more than two tables. Always use clear aliases (like `e` and `d`) to keep queries readable.

```SQL
SELECT e.Name, d.DepartmentName, m.ManagerName
FROM Employees e
INNER JOIN Departments d
ON e.DepartmentID = d.DepartmentID
INNER JOIN Managers m
ON d.ManagerID = m.ManagerID;
```

This gets employees with their department and manager.

---

### Aggregates + JOINs

JOINs are often used with aggregate functions to **summarize related data**:

```SQL
SELECT d.DepartmentName, COUNT(e.EmployeeID) AS EmployeeCount
FROM Departments d
LEFT JOIN Employees e
ON d.DepartmentID = e.DepartmentID
GROUP BY d.DepartmentName;
```

This counts employees per department, even for departments with zero employees.
