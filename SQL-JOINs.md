##### Multi-table queries with JOINs
* Tables that share information about a single entity need to have a primary key that identifies that entity uniquely across the database.
* By using the JOIN clause, we can combine row data across two separate tables.

##### INNER JOIN
* The inner join matches rows from the first and second table, which have the same key (defined by the ON constraint).  This creates a result row with the combined columns.  
* After the tables have been joined, the other clauses are then applied.
```
SELECT column, another_table_column, …
FROM mytable
INNER JOIN another_table 
    ON mytable.id = another_table.id
WHERE condition(s)
ORDER BY column, … ASC/DESC
LIMIT num_limit OFFSET num_offset;

```

##### Outer Join
* If the two tables have asymmetric data, then you can use a LEFT JOIN, RIGHT JOIN, or FULL JOIN instead.
```
SELECT column, another_column, …
FROM mytable
INNER/LEFT/RIGHT/FULL JOIN another_table 
    ON mytable.id = another_table.matching_id
WHERE condition(s)
ORDER BY column, … ASC/DESC
LIMIT num_limit OFFSET num_offset;
```
* Have to specify which column to join the data on
* When joining table_A to table_B
  * LEFT JOIN includes rows from table_A regardless of whether they match a row in table_B
  * RIGHT JOIN is the same, but reversed
  * FULL JOIN means rows from both tables are kept, whether a matching row exists in the other table.

Source: https://sqlbolt.com/lesson/select_queries_with_joins