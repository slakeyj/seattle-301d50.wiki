#### SQL - Structured Query Language
* A language designed to allow both technical and non-technical users to query, manipulate, and transform data from a relational database.

##### Relational Databases
* Represents a collection of related (2 dimensional) tables
* Each table is similar to an excel spreadsheet with a fixed number of columns and any number of rows of data.

##### Select Queries
* Select statements (queries) are used to retrieve data
* Declares what data we are looking for, where to find it in the database, and how to transform it (if wanted) before it is returned
``` 
SELECT column, another_column, ...
FROM my table;
```

##### Queries with constraints
* To filter certain results form being returned, use the WHERE clause
* Add more conditions with AND/OR
* Some conditional statements that can be use are = , != , < , > , >=, BETWEEN, NOT BETWEEN ... AND..., IN(...), NOT IN(...), etc.

#### Filtering and Sorting Query Results
* DISTINCT keyword - discards rows that have a duplicate column
* ORDER BY column ASC/DESC;
  * sorted alpha-numerically based on columns value
* LIMIT - reduce number of rows to return
* OFFSET - specify where to begin the number rows from

#### Inserting Rows
* INSERT INTO mytable
* VALUES (value, value, value)
* Each row of data you insert should contain values for every corresponding column in the table

##### Updating Rows
```
UPDATE mytable
SET column = value,
    other_col = another val
WHERE condition
```
* It is common to make mistakes when updating rows.  Try to set WHERE clause first.

##### Deleting Rows
```
DELETE FROM mytable
WHERE condition
```

##### Creating Tables
```
CREATE TABLE IF NOT EXISTS mytable (
    column DataType TableConstraint DEFAULT default_value,
    another_column DataType TableConstraint DEFAULT default_value,
    …
);
```

##### Altering Tables
```
ALTER TABLE mytable
ADD column DataType OptionalTableConstraint 
    DEFAULT default_value;
```

##### Removing Columns
```
ALTER TABLE mytable
DROP column_to_be_deleted;
```

##### Renaming the Table
```
ALTER TABLE mytable
RENAME TO new_table_name;
```


##### Dropping Tables
* This is a way to remove tables and all of their data entirely.
```
DROP TABLE IF EXISTS mytable;
```

* Database may throw an error if the table doesn't exist.
* If there are other tables dependent on the table you want to drop, you will have to update those tables first so they are no longer dependent. 