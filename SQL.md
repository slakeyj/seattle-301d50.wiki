* have search query in all tables

* ```$ brew services start postgress```
* ```$ psql ``` opens up database
* ```$ \l``` to view all databases
* ```\c city_explorer``` to open that database
* ```$ \dt``` shows tables
* ```$ \d locations``` describes location tables, can build a handlebars template based on these

* ``` psql -f schema.sql -d city_explorer``` -d is database, city_explorer is where you want the file to run (MUST DO THIS WITHIN FOLDER YOU WANT THIS TO COME FROM)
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
// do not need this part for lab, just to test if things work
INSERT INTO locations (search_query, formatted_query, latitude, longitude)
VALUES
('las vegas', 'Las VEGASSS', 33.3333333, 122.222222);
```
* Can copy/paste into terminal


#### 
pg postgres package, lets us talk to postgres
```
$ npm install -S pg
```

```
const pg - require('pg')
const client = new pg.Client(process.env.DATABASE_URL);
// need to tell client to connect
client.connect();
// capture any errors on postgres side and log them in javascript
client.on('error, (error) => console.error(error);s
```
* in .env put in 
```
DATABASE_URL=postgres://localhost:5432/DBNAME
```
* in superagent.get
```
// SQL INSERTION
// client.query takes two arguments, a sql query and values
client.query(
// javascript has nothing to do with making this work
// first arg
INSERT INTO locations (search_query, formatted_query, latitude, longitude)
VALUES
($1, $2, $3, $4);,
//2nd arg
// $1 will be replaced with the value of the first index of my 2nd argument array (newLocation.search_query)
// so if search was 'boston', 'boston' would replace $1
[newLocation.search_query, newLocation.formatted_query, newLocation.latitude, newLocation.longitude]
)
```
* Client is the one that starts the request and asks questions to postgresql
* 5432 is where our postgres lives

```
\c city_explorer
SELECT * from Locations
// to see all of the search queries that have been made
// client.query makes this possible
```

* A much cleaner way to write this
```
// don't forget ticks
const sqlQueryInsert = INSERT INTO locations (search_query, formatted_query, latitude, longitude)
VALUES
($1, $2, $3, $4);,
const valuesArray = [newLocation.search_query, newLocation.formatted_query, newLocation.latitude, newLocation.longitude]
// client.query takes in a string and array and smooshes them into a proper sql statement 
client.query(sqlQueryInsert, valuesArray);
```
* Before all of this, in app.get
```
// don't forget ticks
client.query(SELECT * FROM locations WHERE search_query=$1, [searchQuery]).then(sqlResult => {
  // if it exists in the database, give it to the front end (this helps to avoid redundancies in your table)
  // way more efficient
  if(sqlResult.rowCount > 0){
    // don't copy paste this, you don't need all of the results
    response.send(sqlResult.rows[0])
    
  } else {
    //if not, wrap the closing of this else statement around everything else in app.get
  }
})
```
* pg constructs stuff into an object