1. [Main setup](#Main-setup)
2. [Change application poperties](#Change-application-poperties)
3. [Automated Data Initialization](#Automated-Data-Initialization)
4. [Endpoints](#Endpoints)

***

# Main setup
1. At start, you need to fork this repository.
2. To run this project, you need to make sure you have the following components installed:
   * Some kind of IDE e.g. IntelliJ IDEA Ultimate ([download here](https://www.jetbrains.com/idea/download/#section=windows))
   * JDK 11 ([installation guide](https://www.oracle.com/java/technologies/javase/jdk11-archive-downloads.html))
   * Apache Maven ([download here](https://maven.apache.org/download.cgi), [installation guide](https://maven.apache.org/install.html))
   * MySql ([installation guide](https://dev.mysql.com/doc/mysql-installation-excerpt/8.0/en/))
   * Tomcat 9 ([installation guide](https://medium.com/@ngotantien/how-to-install-apache-tomcat-9-on-windows-mac-os-x-ubuntu-and-get-started-with-java-servlet-45f959d7ee0a))

3. Use [MySql Workbench](https://dev.mysql.com/downloads/workbench/) for create a [new conntection](https://dev.mysql.com/doc/workbench/en/wb-getting-started-tutorial-create-connection.html).
4. Create new Schema (database).
    * In **Default Charset** drop-down list use **UTF-8**.
    * In **Default Collation** drop-down list use **utf8_general_ci**.
5. You need create tables used workbench. 
    * You need find file *src -> main -> resources -> init_db.sql**
    * In file yo can find SQL commands. 
    * Copy SQL script from it. Move the copied script to editor panel, then execute it.
***
## Change application poperties

You nedd to find `ConnectionUtil.class`

```
private static final String URL = "YOURE URL"
private static final String USERNAME = "YOURE USERNAME";
private static final String PASSWORD = "YOURE PASSWORD";
private static final String JDBC_DRIVER = "YOURE DRIVER";
```


