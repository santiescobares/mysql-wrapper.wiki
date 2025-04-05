Download latest mysql-wrapper JAR and grab it into your project's structure. You will need to add [mysql-connector](https://mvnrepository.com/artifact/mysql/mysql-connector-java), [HikariCP](https://mvnrepository.com/artifact/com.zaxxer/HikariCP) and [slf4j-api](https://mvnrepository.com/artifact/org.slf4j/slf4j-api) too.
  
If you use Maven:
```xml
<!-- MySQL Wrapper -->
<dependency>
    <groupId>net.escosoft</groupId>
    <artifactId>mysql-wrapper</artifactId>
    <version>LATEST</version>
</dependency>
<!-- MySQL Connector Java Driver -->
<dependency>
    <groupId>com.mysql</groupId>
    <artifactId>mysql-connector-j</artifactId>
    <version>LATEST</version>
</dependency>
<!-- HikariCP and SLF4J (required for logging) -->
<dependency>
    <groupId>com.zaxxer</groupId>
    <artifactId>HikariCP</artifactId>
    <version>LATEST</version>
</dependency>
<dependency>
    <groupId>org.slf4j</groupId>
    <artifactId>slf4j-api</artifactId>
    <version>LATEST</version>
</dependency>
```