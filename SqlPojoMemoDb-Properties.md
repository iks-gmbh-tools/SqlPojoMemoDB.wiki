The SqlPojoMemoDb can be configued by the following properties (default values in parantheses):

**REPLACE_EMPTY_STRING_BY_NULL** (true)
In a ORACLE database saving an empty String ("") results into an null values. To avoid this behaviour set this property to false.


**USE_ORACLE_DUAL_TABLE** (true)
In ORACLE databases (and others) the DUAL table is a special one-row, one-column table present by default. It is suitable for use in selecting a pseudo column, e.g. 'select SEQUENCE.nextval from dual'. To avoid the use of this table set this property to false.

**SUPPORT_MYSQL** (true)
MySql comes with a number of specific data types. If you do not want to support the following MySql specific data types, set this property to false:

INTEGER, INT, SMALLINT, TINYINT, MEDIUMINT, BIGINT

DECIMAL, NUMERIC, FLOAT, DOUBLE

TEXT, TINYTEXT, MEDIUMTEXT, LONGTEXT

BIT

To change any property, create a file called 'SqlPojoMemoDb.properties' containing the corresponding properties and their values and put it in the project root next to the pom file that defines a dependency to the SqlPojoMemoDb jar file.