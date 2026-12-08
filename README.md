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