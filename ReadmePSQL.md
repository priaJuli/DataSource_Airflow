psql -d transaction_db -U airflow

# cheat sheet

\l => show all dbs

\c {dbname} => use db

\dt => show all tables of db

\q => Exit psql console

\d {table_name} => describe table

\dn => list all schemas

\df => List functions and procedure

\du => List user and privileges

CREATE DATABASE DBNAME

DROP DATABASE IF EXISTS DBNAME

CREATE SCHEMA staging;

CREATE SCHEMA production;

ALTER TABLE TBLNAME ADD COLUMN COLNAME INT;

ALTER TABLE TBLNAME DROP COLUMN COLNAME;

ALTER TABLE TBLNAME ALTER COLUMN COLNAME TYPE VARCHAR(100);

-- Standard B-Tree Index (For lookups, sorting, ranges)

CREATE INDEX name_index ON name_table (namecol, namecol, namecol);

-- Partial Index (Indexes only a subset of data; saves space)

CREATE INDEX name_index ON name_table (namecol) 
WHERE namecol > 10000;

-- 1. Export from server table to a CSV file
COPY name_table TO '/tmp/export_data.csv' WITH (FORMAT CSV, HEADER);

-- 2. Import from a local machine file via psql console (Recommended for Docker environments)

\copy name_table FROM '/home/user/datasets/raw_data.csv' WITH (FORMAT CSV, HEADER, DELIMITER ',');

SELECT indexname, indexdef
FROM pg_indexes
WHERE tablename = 'transaction_east';
