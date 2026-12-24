# Databases

[← Back to main Interview Prep guide](../README.md)

## Table of Contents
- [SQL and NoSQL](#sql-and-nosql)
	- [NoSQL](#nosql)
- [Database & DBMS](#database)
- [SQL Sublanguages (DDL, DML, DCL, TCL)](#ddl)
- [Relational Databases](#relational-databases)
- [Normalization](#normalization)
- [Transaction](#transaction)
- [File Structures & Indexes](#file-structures)
- [ETL & Data Pipelines](#etl-extract-transform-load)

-----------------------

## SQL and NoSQL
> **SQL** is a standard querry language for storing, manipulating and retrieving data in databases.

Format of a SQL query:
- SELECT
- FROM
- WHERE
- GROUP BY
- HAVING
- ORDER BY

**Example:**
```sql
SELECT CustomerName, City 
FROM Customers
WHERE CustomerName='John Smith';
```
  
**Left join example:**
```sql
SELECT Customers.CustomerName, Orders.OrderID
FROM Customers
LEFT JOIN Orders ON Customers.CustomerID = Orders.CustomerID
ORDER BY Customers.CustomerName;
```

What are the SQL aggregate functions?
- COUNT
- SUM
- AVG
- MIN / MAX

Other common SQL clauses & operations (not aggregate functions): `GROUP BY`, `HAVING`, `DISTINCT`, `CASE`, `JOIN`

What are the different types of joins and can you explain them?  

What is a view?  

What are entities and relationships?

[SQl Interview Questions](https://www.interviewbit.com/sql-interview-questions/)  

------

SQL vs NoSQl:  
SQL | NoSQL
------------ | -------------
vertically scalable | horizontally scalable
table based | document, key-value, graph or wide-column stores
better for multi-row transactions | better for unstructured data like documents or JSON
  
[7 Database Paradigms (video)](https://www.youtube.com/watch?v=W2Z7fbCLSTw&list=PLIin1ELTMmjYRmbQo_fYwU2vWtaK5CXxp&index=1)  
  
### NoSQL

NoSQL is a collection of data items represented in a key-value store, document store, wide column store, or a graph database. Data is denormalized, and joins are generally done in the application code. Most NoSQL stores lack true ACID transactions and favor eventual consistency.  

**Key-Value Store**
> Abstraction: hash table

A key-value store generally allows for O(1) reads and writes and is often backed by memory or SSD. Data stores can maintain keys in lexicographic order, allowing efficient retrieval of key ranges. Key-value stores can allow for storing of metadata with a value.
- [Key-value database](https://en.wikipedia.org/wiki/Key-value_database)
- [Redis documentation](https://redis.io/docs/latest/)

**Document Store**
> Abstraction: key-value store with documents stored as values

A document store is centered around documents (XML, JSON, binary, etc), where a document stores all information for a given object. Document stores provide APIs or a query language to query based on the internal structure of the document itself. *Note, many key-value stores include features for working with a value's metadata, blurring the lines between these two storage types.*
- [MongoDB architecture](https://www.mongodb.com/resources/products/fundamentals/mongodb-architecture)

**Wide Column Store**
> Abstraction: nested map

A wide column store's basic unit of data is a column (name/value pair). A column can be grouped in column families (analogous to a SQL table). Super column families further group column families. You can access each column independently with a row key, and columns with the same row key form a row. Each value contains a timestamp for versioning and for conflict resolution.

- [Big Table](https://www.read.seas.harvard.edu/~kohler/class/cs239-w08/chang06bigtable.pdf)
- [Cassandra](https://docs.datastax.com/en/archived/cassandra/3.0/cassandra/architecture/archIntro.html)

**Graph Database**
> Abstraction: graph

In a graph database, each node is a record and each arc is a relationship between two nodes. Graph databases are optimized to represent complex relationships with many foreign keys or many-to-many relationships.

Graphs databases offer high performance for data models with complex relationships, such as a social network
- [Neo4j](https://neo4j.com/)
- [FlockDB](https://blog.twitter.com/2010/introducing-flockdb)
  

**BASE** is often used to describe the properties of NoSQL databases. In comparison with the CAP Theorem, BASE chooses availability over consistency.  
- **Basically available** - the system guarantees availability.
- **Soft state** - the state of the system may change over time, even without input.
- **Eventual consistency** - the system will become consistent over a period of time, given that the system doesn't receive input during that period.

-----------------------------------

## Database:
> A database is a collection of related data which represents some aspect of the real world. A database system is designed to be built and populated with data for a certain task.

## Database Management System (DBMS):
- **Database Management System** is a software for storing and retrieving users' data while considering appropriate security measures. It consists of a group of programs which manipulate the database. The DBMS accepts the request for data from an application and instructs the operating system to provide the specific data. In large systems, a DBMS helps users and other third-party software to store and retrieve data. 
  
Database management systems were developed to handle the following difficulties of typical File-processing systems supported by conventional operating systems. 
1. Data redundancy and inconsistency 
2. Difficulty in accessing data 
3. Data isolation – multiple files and formats 
4. Integrity problems 
5. Atomicity of updates 
6. Concurrent access by multiple users 
7. Security problems 

## DDL:
- DDL is short for **Data Definition Language**, which deals with database schemas and descriptions, of how the data should reside in the database.
   - **CREATE** 
      - to create a database and its objects like (table, index, views, store procedure, function, and triggers)
   - **ALTER** 
      - alters the structure of the existing database
   - **DROP** 
      - delete objects from the database
   - **TRUNCATE** 
      - remove all records from a table, including all spaces allocated for the records are removed
   - **RENAME** 
      - rename an object

## DML:
- DML is short for **Data Manipulation Language** which deals with data manipulation and includes most common SQL statements such SELECT, INSERT, UPDATE, DELETE, etc., and it is used to store, modify, retrieve, delete and update data in a database.
   - **SELECT** 
      - retrieve data from a database
   - **INSERT** 
      - insert data into a table
   - **UPDATE** 
      - updates existing data within a table
   - **DELETE** 
      - Delete specific records matching a `WHERE` condition (or all rows if `WHERE` is omitted)
   - **MERGE** 
      - UPSERT operation (insert or update)

## DCL:
- DCL is short for **Data Control Language** and is mostly concerned with rights, permissions and other controls of the database system.
   - **GRANT** 
      - allow users access privileges to the database
   - **REVOKE** 
      - withdraw users access privileges given by using the GRANT command

## TCL:
- TCL is short for **Transaction Control Language** which deals with a transaction within a database.
   - **COMMIT** 
      - commits a Transaction
   - **ROLLBACK** 
      - rollback a transaction in case of any error occurs ● SAVEPOINT - to roll back the transaction making points within groups

## Relational Databases:

### ER diagram: 
- ER diagram or Entity Relationship diagram is a conceptual model that gives the graphical representation of the logical structure of the database. 
- It shows all the constraints and relationships that exist among the different components. 
- An ER diagram is mainly composed of following three components- Entity Sets, Attributes and Relationship Set. 
  
  
- Roll_no is a primary key that can identify each entity uniquely.
- Thus, by using a student's roll number, a student can be identified uniquely. 

### Entity Set: 
An entity set is a set of the same type of entities. 
- Strong Entity Set: 
   - A strong entity set is an entity set that contains sufficient attributes to uniquely identify all its entities. 
   - In other words, a primary key exists for a strong entity set. 
   - Primary key of a strong entity set is represented by underlining it. 
- Weak Entity Set: 
   - A weak entity set is an entity set that does not contain sufficient attributes to uniquely identify its entities. 
   - In other words, a primary key does not exist for a weak entity set. 
   - However, it contains a partial key called a discriminator. 
   - Discriminator can identify a group of entities from the entity set. 
   - Discriminator is represented by underlining with a dashed line. 
   
#### Relationship: 
A relationship is defined as an association among several entities. 
- **Unary Relationship Set -**
   -  Unary relationship set is a relationship set where only one entity set participates in a relationship set. 
- **Binary Relationship Set -**
   -  Binary relationship set is a relationship set where two entity sets participate in a relationship set. 
- **Ternary Relationship Set -**
   -  Ternary relationship set is a relationship set where three entity sets participate in a relationship set. 
- **N-ary Relationship Set -**
   -  N-ary relationship set is a relationship set where ‘n’ entity sets participate in a relationship set. 

### Attributes: 
Attributes are the descriptive properties which are owned by each entity of an Entity Set. 
- **Types of Attributes:** 
  - **Simple Attributes -**
     -  Simple attributes are those attributes which cannot be divided further. Ex. Age 
  - **Composite Attributes -**
     -  Composite attributes are those attributes which are composed of many other simple attributes. Ex. Name, Address 
  - **Multi Valued Attributes -**
     -  Multi valued attributes are those attributes which can take more than one value for a given entity from an entity set. Ex. Mobile No, Email ID
  - **Derived Attributes -**
     -  Derived attributes are those attributes which can be derived from other attribute(s). Ex. Age can be derived from DOB. 
  - **Key Attributes -**
     -  Key attributes are those attributes which can identify an entity uniquely in an entity set. Ex. Roll No. 
- The set of all those attributes which can be functionally determined from an attribute set is called a **closure of that attribute set** 

### Constraints: 
- Relational constraints are the restrictions imposed on the database contents and operations. They ensure the correctness of data in the database. 
   - **Domain Constraint -**
      -  Domain constraint defines the domain or set of values for an attribute. It specifies that the value taken by the attribute must be the atomic value from its domain. 
   - **Tuple Uniqueness Constraint -**
      -  Tuple Uniqueness constraint specifies that all the tuples must be necessarily unique in any relation. 
   - **Key Constraint -**
      -  All the values of the primary key must be unique. The value of the primary key must not be null. 
   - **Entity Integrity Constraint -**
      -  Entity integrity constraint specifies that no attribute of primary key must contain a null value in any relation.
   - **Referential Integrity Constraint -**
      -  It specifies that all the values taken by the foreign key must either be available in the relation of the primary key or be null. 

**Primary Key (PK):**  
A column with a unique value for each row.  
Although not all database management systems (DBMS) require you to put a PK into each table, from a design perspective a PK is a requirement. No table should be without one.
  
**Foreign Key (FK):**  
These define relationships between tables. When you want a row in one table to be linked to a row in another table, you place a FK column in the child table and use the value of the parent row's PK as the value of the FK field.

**Composite Key:**  
This is a key that is made up of more than one column.  
This is typically used when you want to prevent a table from using the same combination of values twice. For example, in a table that lists item prizes for shops, you would only want each shop to have a single price for each item. So, you create a FK for the shop and a FK for the item, and then you create a composite PK out of those two columns. This would cause the DBMS to forcefully restrict entries that would create rows where the combined values of these fields are duplicated. - This type of key is commonly used in N:M relationships.

**One-To-One (1:1) relationship:**  
A relationship between two tables, where a single row in one table is linked to a single row in another table.  
This type of relationship is practically non-existent in normalized relational designs. They exist mostly to get around limitations in databases like Access, where the number of columns was limited, thus creating the need to split tables up. They are also sometimes used to optimize the performance of the database.

**One-To-Many (1:N) relationship:**  
A relationship between two tables, where multiple rows in a child table can be linked to a single row in a parent table.
This is in fact the only "real" type of relationship in a relational database.

**Many-To-Many (N:M) relationship:**  
A relationship between two tables, where multiple rows in one table can be linked to multiple rows in another table.  
This type is "artificial" in a a way, because this kind of relationship can not be created directly between tables. To accomplish this type of relationship you need to create a third table; an intermediary table that contains FKs to both parents, linked via a set of 1:N relationships.

## Normalization:  
To help us properly design our tables we have a set of guidelines which, if followed properly, will help reduce the redundancy and chance of data corruption. We call this "Normalization".  
[Database Normalization walkthrough](https://www.databasestar.com/database-normalization/)  

There are several steps involved in normalizing a database. The steps are referred to as "Normal Forms". There are at least 7 NF. Each NF requires that the NF before it has also been satisfied. The spot between 3NF and 4NF is reserved for the BCNF (Boyce-Codd normal form), which was developed later as a slightly stronger version of the 3NF. Tables that have reached the 3NF are generally considered "normalized".  
- **1NF:** tables must not contain repeating groups of data
- **2NF:** no field should only be partially dependent on any candidate key
- **3NF:** columns should depend only upon the primary key of the table

[**Denormalization**](https://en.wikipedia.org/wiki/Denormalization) is the process of improving the read speed in a database at the expense of write performance, by adding redundant copies of data and by grouping.  
[When to Denormalize](https://dba.stackexchange.com/questions/4622/when-should-you-denormalize/15798#15798)
  
## Transaction: 
- Transaction is a single logical unit of work formed by a set of operations. 
 
**Operations in Transaction:** 
  - **Read Operation -**
     - Read(A) instruction will read the value of ‘A’ from the database and will store it in the buffer in main memory. 
  - **Write Operation –**
     - Write(A) will write the updated value of ‘A’ from the buffer to the database. 

**Transaction States:** 
   - **Active State –** 
     - This is the first state in the life cycle of a transaction. 
     - A transaction is called in an active state as long as its instructions are getting executed. 
     - All the changes made by the transaction now are stored in the buffer in main memory. 

   - **Partially Committed State –** 
      - After the last instruction of the transaction has been executed, it enters into a partially committed state. 
      - It is not considered fully committed because all the changes made by the transaction are still stored in the buffer in main memory. 
      
   - **Committed State –** 
      - After all the changes made by the transaction have been successfully stored into the database, it enters into a committed state. 
   
   - **Failed State –** 
      - When a transaction is getting executed in the active state or partially committed state and some failure occurs due to which it becomes impossible to continue the execution, it enters into a failed state. 
      
   - **Aborted State –** 
      - After the transaction has failed and entered into a failed state, all the changes made by it have to be undone. 
      - To undo the changes made by the transaction, it becomes necessary to roll back the transaction. 
      - After the transaction has rolled back completely, it enters into an aborted state. 
   - **Terminated State –** 
      - After entering the committed state or aborted state, the transaction finally enters into a terminated state where its life cycle finally comes to an end.
  
## File Structures: 
- **Primary Index:**
   - A primary index is an ordered file, records of fixed length with two fields. First field is the same as the primary key as a data file and the second field is a pointer to the data block, where the key is available. The average number of block accesses using index = log2 Bi + 1, where Bi = number of index blocks. 
- **Clustering Index:** 
   - Clustering index is created on data file whose records are physically ordered on a non-key field (called Clustering field). 
- **Secondary Index:** 
   - Secondary index provides secondary means of accessing a file for which primary access already exists.  
  
**B-Tree / B+ Tree**  
A self-balancing search tree commonly used for database indexes (most relational databases like PostgreSQL and MySQL/InnoDB use **B+ Trees**, where record pointers live in linked leaf nodes for fast range scans).  
- In a B-Tree, every level stores keys and data pointers pointing to a block or record.

**Properties of B-Trees:** 
- Root of B-tree can have children between **2** and **P**, where P is Order of tree. 
- **Order of tree –** Maximum number of children a node can have. 
- Internal node can have children between **⌈ P/2 ⌉** and **P** 
- Internal node can have keys between **⌈ P/2 ⌉ – 1** and **P-1**
  
[Database Indexes](http://20bits.com/article/interview-questions-database-indexes)

## ETL (Extract, Transform, Load)  
Extract Transform Load is the procedure for copying data into a different system. We do this to gather and clean data and transfer the data into an easily stored and queryable form.  
[Databricks ETL](https://www.databricks.com/discover/etl)  

## Data Pipeline
[Hazelcast a data pipeline](https://hazelcast.com/foundations/event-driven-architecture/data-pipeline/)

----------------------------

[Link to top](#table-of-contents) | [← Back to main guide](../README.md)
