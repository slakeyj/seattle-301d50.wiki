* ```$ brew services start postgress```
* ```$ psql ``` opens up database
* ```$ \l``` to view all databases
* ```\c city_explorer``` to open that database
* ```$ \dt``` shows tables
* ```$ \d locations``` describes location tables, can build a handlebars template based on these
* Case is not read by postgresql, camel case doesn't work well. use snake_case
* ```SELECT * FROM locations;``` to see all
* **Conditions** ```SELECT * FROM locations where search_query='boston';``` 
#### Create Table 
```CREATE TABLE test(
(# id SERIAL PRIMARY KEY,
``` 
given as first argument for all tables to create id
```
(# name TEXT,
(# number INT,
(# nickname VARCHAR(255)
```
Close it out
```
(# );
CREATE TABLE
```
#### Add data to table 
```INSERT INTO test_table (name, coolness, nickname) VALUES ('nick', 9, 'teacher'); ```
* values have a 1:1 ratio. Doesn't have to be all columns.
```
INSERT into test_table (name) Values ('Sharina');
```
* Then look at your table
```
SELECT * FROM test_table
```
#### Schema file to create table (schema.sql)
* First, wipe out old data
```
DROP TABLE IF EXISTS locations;
CREATE TABLE locations (
  id SERIAL PRIMARY KEY,
  search_query VARCHAR(255),
  formatted_query VARCHAR(255),
  latitude NUMERIC(10,7),
  longitude NUMERIC(10,7)
);

INSERT INTO locations (search_query, formatted_query, latitude, longitude)
VALUES
('las vegas', 'Las VEGASSS', 33.3333333, 122.222222);
```
* Can copy/paste into terminal
OR
* ``` psql -f schema.sql -d city_explorer``` -d is database, city_explorer is where you want the file to run

