Download latest mysql-wrapper JAR and grab it into your project's structure. You will need to add [mysql-connector](https://mvnrepository.com/artifact/mysql/mysql-connector-java), [HikariCP](https://mvnrepository.com/artifact/com.zaxxer/HikariCP) and [slf4j-api](https://mvnrepository.com/artifact/org.slf4j/slf4j-api) too.

If you use Maven, add the following lines to your pom.xml
```xml
<repository>
    <id>jitpack.io</id>
    <url>https://jitpack.io</url>
</repository>

<dependency>
    <groupId>com.github.santiescobares</groupId>
    <artifactId>mysql-wrapper</artifactId>
    <version>LATEST</version>
</dependency>
```

Required MySQL and HikariCP dependencies

```xml
<dependency>
    <groupId>com.mysql</groupId>
    <artifactId>mysql-connector-j</artifactId>
    <version>LATEST</version>
</dependency>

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