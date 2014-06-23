1. [Install Java](http://www.oracle.com/technetwork/java/javase/downloads/index.html)
2. [Install Maven](http://maven.apache.org/download.cgi)
3. [Install MySql](http://dev.mysql.com/downloads/mysql/)
 1. Create a database
  1. ```mysql -u root -e `create database cointrader;` ``` _this is mysql root not system root_
4. `git clone https://github.com/timolson/cointrader.git`
5. `cd cointrader`
6. Build with maven (the default goal is `package`):
 1. `mvn`
7. OPTIONAL: Create a file `cointrader.properties` in the current directory.  You may configure additional settings here, like a database username and password.  See cointrader-default.properties for information.
8. Initialize the database with:
 1. `./cointrader.sh reset-database`
9. Start a process to save market data in the db:
 1. `./cointrader.sh save-data &`
 2. for example, to run the data collector, invoke
  1. `java -jar code/target/cointrader-0.2-SNAPSHOT-jar-with-dependencies.jar save-data`
10. If you get errors about "sun.security.provider.certpath.SunCertPathBuilderException: unable to find valid certification path to requested target", it is because BTC-e uses an SSL cert whose root CA is not recognized by Java 7.  To fix this problem, run `installCert.sh`

Continue to [[Run Modes]]