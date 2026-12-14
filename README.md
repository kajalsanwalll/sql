## SQL - Structured Query Language

Terminology:
 
 * Datum = data 
 * Database = collection of data
 * Table = rows and columns
 * Record = a single row
 * Relational Database management system (RDBMS)


 ## Creating a database with sql queries.

 CREATE DATABASE chai_store_db;

 CREATE TABLE chai_store (     
    id SERIAL PRIMARY KEY,     
    chai_name VARCHAR(50),      
    price DECIMAL(5,2),       
    chai_type VARCHAR(100),        
    available BOOLEAN         
 );

 ## Inserting into a table using sql queries.

 INSERT INTO chai_store(       
    chai_name, price, chai_type, available)      
  VALUES ('Masala Chai', 30.00, 'Spiced', TRUE),       
          ('Green Chai', 25.00, 'Herbal', TRUE),        
          ('Black Chai', 20.00, 'Classic', TRUE),       
          ('Iced Chai', 35.00, 'Cold', FALSE),        
          ('Oolong Chai', 40.00, 'Speciality', TRUE);


## Check what is written in table

SELECT * FROM chai_store;

## check what's in table and display as some other name

SELECT chai_name AS "CHAI NAME", price AS "Cost in INR" FROM chai_store;


## Search in a table with sql


// what all drinks have 'chai' word in them?               
SELECT *  FROM chai_store WHERE chai_name LIKE '%Chai%';


// drinks less than 30.00 rs?
SELECT * FROM chai_store WHERE price <30;


## Put in ascending or descending order

SELECT * FROM chai_store ORDER BY price DESC;     


## Update things in a table 

UPDATE chai_store       
SET price = 38.00, available = TRUE     
WHERE chai_name = 'Iced Chai';


## Remove something in a table

DELETE FROM chai_store    
WHERE chai_name = 'Black Chai';


## Entity-Relationship Diagrams

<img src="/Screenshot 2026-12-08 at 8.34.04 PM.png">



## Some theory

## DDL - Data Definition Language

Defines or modifies database structures.

CREATE

eg:  CREATE DATABASE db;

ALTER

eg:  ALTER TABLE products ADD stock INT DEFAULT 0;     
eg 2: ALTER TABLE products ALTER COLUMN price TYPE DECIMAL(12,2);    
eg 3: ALTER TABLE products DROP COLUMN category;    

DROP

eg: DROP TABLE products;    


TRUNCATE

eg: TRUNCATE TABLE products //deletes data but keeps table's structure.  

RENAME

eg: ALTER TABLE products RENAME TO inventory;      
eg: ALTER TABLE products RENAME COLUMN name TO product_name;   


## DML - Data Manipulation Language

Manipulation of data inside the tables.

INSERT

eg: INSERT INTO products(name, price, stock)        
VALUE('Tee', 50.00, 10);

UPDATE

eg: UPDATE products     
SET price = 100.00 WHERE name = 'Tee';

DELETE 

eg: DELETE FROM products
WHERE name = 'Tee';

SELECT

eg: SELECT * FROM products;


## DCL - Data Control Language

granting or revoking privileges on the database.

GRANT 

eg: GRANT SELECT ON products TO Kajal;
eg2: GRANT UPDATE, INSERT ON products TO sales_team;


REVOKE 

eg: REVOKE UPDATE,INSERT ON products FROM sales_team;


## Transaction Control Language

deals with transaction management in the database. Transactions ensure a series of DML statements are executed successfully or not at all (Atomicity).

BEGIN,COMMIT,ROLLBACK,SAVEPOINT

BEGIN

eg: BEGIN;    
INSERT INTO products(name,price,stock)      
VALUE('Jacket',3000.00,5);       
UPDATE inventory SET stock = stock - 5      
WHERE name = 'Jacket';       
COMMIT;

BEGIN;
-- Create a Savepoint --       
SAVEPOINT savepoint1;   
-- Perform some operation --                
INSERT INTO products(name,price,stock)        
VALUES('Jeans', 3000.00,6); 
-- Rollback to savepoint1, if needed --      
ROLLBACK TO savepoint1;

## Data Tranfer Objects - DTO

objects or structures used to transfer data between different layers of an application,eg database and application layer.

## Data Query Language

DQL is often considered a part of DML, specifically focusing on queries that retrieve data from the database.SELECT is the only DQL command.


## Data Normalization

key requirements for 1NF:       
* Atomicity.     
* Unique column names      
* Uniqueness of records       
* No repeating groups


key requirements for 2NF:     
* it is in first normal form.       
* doesnt have any non-prime attribute that is functionally dependent on any proper subset of any candidate key of the relation (lacks partial dependencies).       
* A non-prime attribute of a relation is an attribute that is not a part of any candidate key of the relation.      


## Joins

<img src="/Screenshot 2026-12-14 at 6.23.58 PM.png">


## Inner queries

eg: SELECT customer_name        
FROM customers     
WHERE customer_id IN(        
  SELECT customer_id      
  FROM orders      
  WHERE product_name = 'T-Shirt'       
)

