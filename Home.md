Welcome to the SqlPojoMemoDB wiki!

This database is actually a fake, because it supports only a fraction of a full scaled SQL database.

However, the SQL features supported make this fake db feel like a real one and could be extremely handy in your unit tests.

It is very lightweight because its a pure Java implementation that does not depend on any framework.

**Supported features are:**

- creating and deleting tables,
- inserting, updating, deleting rows of data in a table
- selecting a subset of columns from a table
- validating for type safety (data values are only accepted if they match their column type) for 
  following supported column types: 
    NUMBER    e.g. NUMBER(10,2), NUMBER(1) or NUMBER  
    VARCHAR2  e.g. VARCHAR2(50) or VARCHAR2(50 CHARS)  
    DATE
- selecting a subset of data rows from a table by where clauses (only AND operator)
  using supported comparator types:  =,   <>,  IS NULL,  IS NOT NUL
- nullable check
- PreparedStatement and ResultSet for the following supported Java types:
  String, int, long 
- SQL functions to_date and to_char for date columns
- using table alias names in select statements
- joining of tables (using ANSI and NON-ANSI syntax) but only JOIN or INNER JOIN with "="-comparator in join condition
- support of sequences


**Currently not supported features are e.g.:**

- constraints of any type
- orderBy
- joining of tables other than INNER JOIN and joining with comparators in join condition other than "="
- alter table (modifying table structure after creating)
- commit
- multi-threaded access to the data in the db
- unsupported comparator types in where clauses:  <=,   <,   >,  >=, like
- unsupported OR operator for where clauses
- JOINs
- SQL functions such as count, max, min
- subselects
- WITH clauses


