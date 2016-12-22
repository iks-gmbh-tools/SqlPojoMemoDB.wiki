Welcome to the SqlPojoMemoDB wiki!

This database is actually a fake, because it supports only a subset of features of a fully functional SQL database. However, the SQL features already supported make the SqlPojoMemoDB feel like a real memory database which is extremely handy for unit testing. It has been development to mock an real database most easily in automated unit tests. 

Please have a look on the [list of supported features](Supported Features).

It is based on pure Java and has only the following dependencies:


    <dependency>
        <groupId>commons-collections</groupId>
        <artifactId>commons-collections</artifactId>
        <version>3.2.1</version>
    </dependency>`

    <dependency>
        <groupId>org.apache.commons</groupId>
        <artifactId>commons-lang3</artifactId>
        <version>3.4</version>
    </dependency>

    <dependency>
        <groupId>joda-time</groupId>
        <artifactId>joda-time</artifactId>
        <version>2.9.4</version>
    </dependency>


All you need is to apply it is to have the SqlPojoMemoDB jar file and its dependencies on your classpath and then just call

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
