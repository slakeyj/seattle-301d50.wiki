#### What is Database Normalization?
* A process used to organize a database into tables and columns.
* A table should be about a specific topic.
* By limiting it this way, you reduce the number of duplicate data in your database.

#### Reasons for Database Normalization
* Minimize duplicate data
  * Duplicated data increases storage and decreases performance.  
  * Duplicated data is more difficult to maintain data changes.
* Minimize or avoid data modification issues
* Simplify queries

#### There are 3 modification anomalies that can occur:
1. Insert Anomaly: cannot record information until we know the information for an entire row.
2. Update Anomaly: If you update the same information in several row, multiple updates need to be made.
3. Deletion Anomaly: deletion of a row causes removal of more than one set of facts.

#### 3 common forms of database normalization:
* All 3 forms depend upon each other.
* First Normal Form: information is store in a relational table. There are no repeating columns.
* Second Normal Form: The table is in first normal form and all the columns **depend on** the table's primary key.
* Third Normal Form: This table is in the second normal form and all its columns are **not dependent on** the primary key.

Source: https://www.essentialsql.com/get-ready-to-learn-sql-database-normalization-explained-in-simple-english/