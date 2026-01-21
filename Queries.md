## Queries

In SQL, every *command* that interacts with the database is called a **query**. Queries can **read**, **insert**, **update**, or **delete** data.  

### Basic structure of a query

A query usually follows this general form:

```SQL
COMMAND target [conditions];
```

- **COMMAND** – The action you want to perform (e.g., `SELECT`, `INSERT`, `UPDATE`, `DELETE`)  
- **target** – The table or view you are working with  
- **conditions** – Optional: criteria to filter or control what is affected  

### SELECT – reading data
The most common query is `SELECT`, which reads data from a table or view.

**Example:**

```SQL
SELECT Name, Age, Location
FROM users;
```

This query retrieves the `Name`, `Age`, and `Location` columns from the `users` table.

#### Filtering results with WHERE

You can use `WHERE` to select only certain rows:

```SQL
SELECT Name, Age
FROM users
WHERE Age > 30;
```

This will return only users older than 30.

#### Sorting results with ORDER BY

You can sort your results:

```SQL
SELECT Name, Age
FROM users
WHERE Age > 30
ORDER BY Age DESC;
```

- `ASC` = ascending order (default)  
- `DESC` = descending order  

#### Limiting the number of rows

```SQL
SELECT Name
FROM users
ORDER BY Name
LIMIT 5;
```

This returns only the first 5 results.

### INSERT – adding data

To add new rows:

```SQL
INSERT INTO users (Name, Age, Location)
VALUES ('Alice', 25, 'Paris');
```

### UPDATE – modifying data

To change existing data:

```SQL
UPDATE users
SET Location = 'Berlin'
WHERE Name = 'Alice';
```

Without a `WHERE` clause, **all rows would be updated**!

### DELETE – removing data

To remove rows:

```SQL
DELETE FROM users
WHERE Age < 20;
```

Again, without `WHERE`, **all rows in the table would be deleted**.

### Combining queries

- `AND` / `OR` – combine multiple conditions in `WHERE`  
- `LIKE` – search by pattern  
- `IN` – check if a value exists in a list  
- `JOIN` – combine data from multiple tables  

> **Tip:** Always start by writing a `SELECT` query first to check which rows would be affected before using `UPDATE` or `DELETE`. This helps prevent accidental data loss.
