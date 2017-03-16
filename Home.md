# Welcome to the SqlPojoMemoDB Wiki
***

SqlPojoMemoDB represents a extremely lightweight (but uncomplete) SQL implementation. It has been developed as a fake memory db in simple plain Java without any dependency to other third part libraries in order to mock a real database most easily in automated unit tests. It supports only a subset of features of a fully functional SQL database. However, the SQL features already supported make the SqlPojoMemoDB feel like a real memory database which is extremely handy for unit testing. 

Please have a look on the list of [[Supported Features]] and the [[Preparation Steps]] to setup the SqlPojoMemoDB.
 
Having the SqlPojoMemoDB jar file and its dependencies on your classpath just call

    SqlPojoMemoDB.execute(createStatementSql);
    SqlPojoMemoDB.execute(insertStatementSql);
    SelectionTable result = SqlPojoMemoDB.execute(selectStatementSql);

Alternatively, you can use the SqlPojoMemoDB the following way:

    Connection javaSqlConnection = SqlPojoMemoDB.getConnection();
    PreparedStatement javaSqlPreparedStatement = javaSqlConnection.prepareStatement(sql);
    javaSqlPreparedStatement.setString(name);
    javaSqlPreparedStatement.setDate(birthday);
    javaSqlPreparedStatement.setInt(age);
    ResultSet javaSqlResultSet = javaSqlPreparedStatement.executeQuery();
    while (javaSqlResultSet.next() {
        // do something
    }

Please note, that after the JVM in which the SqlPojoMemoDB is running has been shut down, all data stored in it is lost, because this is a memory DB optimized for fast execution in unit tests.
