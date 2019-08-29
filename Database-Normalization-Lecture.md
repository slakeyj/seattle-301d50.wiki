#### STEPS

1. Create a new table called bookshelves
2. Populate the bookshelves table with the unique bookshelves data from books.
3. Add bookshelf_id to our existing books table
4. Populate the bookshelf_id column in books from the bookshelf table
5. Delete bookshelf column from books
6. Record DB changes in migrations/(data.now)-add-bookshelf-table.md
7. create database lab14
8. create database lab14_normal with template lab14;
9. create table bookshelves (id SERIAL PRIMARY KEY, name VARCHAR(255));
10. INSERT INTO bookshelves(name) SELECT DISTINCT bookshelf FROM books;
11. ALTER TABLE books ADD COLUMN bookshelf_id INT;
12. UPDATE books SET bookshelf_id=shelf.id FROM (SELECT * FROM bookshelves) AS shelf WHERE books.bookshelf = shelf.name;
  * we are creating the shelf.id right here in this query
  * shelf.id will be set to what the serial primary key was
13. ALTER TABLE books DROP COLUMN bookshelf;
14. ALTER TABLE books ADD CONSTRAINT fk_bookshelves FOREIGN KEY (bookshelf_id) REFERENCES bookshelves(id);
