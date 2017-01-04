**Preparation Steps**

**1.** Put the SqlPojoMemoDB jar file in your maven project folder (e.g. in a  lib subdirectory).

**2.** Add the following dependencies to your pom file

`
    
    <dependency>
        <groupId>com.iksgmbh</groupId>
        <artifactId>sql-pojo-memo-db</artifactId>
        <version>0.0.3</version>
        <type>jar</type>
        <scope>system</scope>
        <systemPath>${project.basedir}/lib/sql-pojo-memo-db-0.0.3.jar</systemPath>
    </dependency>

    <dependency>
        <groupId>commons-collections</groupId>
        <artifactId>commons-collections</artifactId>
        <version>3.2.1</version>
    </dependency>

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
`

**3.** Optionally, if you like to change the default values of the [SqlPojoMemoDb Properties](SqlPojoMemoDb Properties), set your own property values.

***

Now start using the SqlPojoMemoDb class in your code, e.g.

`
    Connection javaSqlConnection = SqlPojoMemoDb.getConnection();
`

For the full method list see [SqlPojoMemoDB -API]( http://htmlpreview.github.com/?https://github.com/iks-github/SqlPojoMemoDB/blob/master/SqlPojoMemoDB.html).
