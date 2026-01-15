# 📘 DML (Data Manipulation Language)

## 🔹 DML Commands
- INSERT
- SELECT
- UPDATE
- DELETE

---

## 🔹 INSERT

### 📌 Purpose
Used to **add a new row into a table**.

### 📖 Syntax
```sql
INSERT INTO table_name (column1, column2)
VALUES (value1, value2);
🧪 Example
sql
INSERT INTO std (name, age, city)
VALUES ('Ravi', 20, 'kkd');
```

```sql
📌 Insert Multiple Rows
sql
INSERT INTO std (name, age, city)
VALUES ('Sai', 24, 'kkd'),
       ('Teja', 23, 'PT');
```

```sql
🔹 SELECT
📌 Purpose
Used to fetch data from the database.

📖 Syntax
sql
SELECT column_name FROM table_name;
🧪 Example
SELECT * FROM std;
📌 * is used to select all columns from the table.
```

```sql 
🔹 SELECT with WHERE Clause
📌 Purpose
Used to fetch records based on a specific condition.

📖 Syntax
sql
SELECT columns
FROM table_name
WHERE condition;
🧪 Example
sql
SELECT name, age
FROM std
WHERE age >= 18;
```

```sql
🔹 SELECT with GROUP BY Clause
📌 Purpose
Used to group rows and perform aggregation functions.

🧪 Example
sql
SELECT country, COUNT(*) AS cus_count
FROM customer
GROUP BY country;
```
```sql
🔹 SELECT with DISTINCT Clause
📌 Purpose
Returns only unique values from a column.

🧪 Example
sql
SELECT DISTINCT country
FROM customer;
```
```sql
🔹 SELECT with HAVING Clause
📌 Purpose
Used to filter grouped data after GROUP BY.

🧪 Example
sql
SELECT country, COUNT(*) AS cus_count
FROM customer
GROUP BY country
HAVING COUNT(*) >= 2;
```

```sql
🔹 SELECT with ORDER BY Clause
📌 Purpose
Used to arrange records in ascending or descending order.

🧪 Example
sql
SELECT *
FROM customer
ORDER BY age DESC;
```

```sql
🔹 UPDATE
📌 Purpose
Used to modify existing records in a table.

📖 Syntax
sql
UPDATE table_name
SET column = value
WHERE condition;
⚠️ Without WHERE, all rows will be updated.

🧪 Example
sql
UPDATE std
SET city = 'Pune', age = 22
WHERE std_id = 2;
```
```sql
🔹 DELETE
📌 Purpose
Used to delete records from a table.

📖 Syntax
sql
DELETE FROM table_name
WHERE condition;
🧪 Example
sql
DELETE FROM std
WHERE std_id = 2;
```

```sql
✅ Summary
DML commands are used to manipulate table data

Very important for SQL fundamentals & interviews

Commonly used in real-time applications

markdown
```
---

### ✅ What you can do next
- Save as **`DML.md`**
- Add this to your **GitHub notes repo**
- Convert to **PDF / Word**
- Create **MCQs / interview questions**
- Add **real-time examples**

Just tell me what you want next 👍