1. [Install Java 1.8](http://www.oracle.com/technetwork/java/javase/downloads/index.html)
2. [Install Maven](http://maven.apache.org/download.cgi)
3. [Install MySql](http://dev.mysql.com/downloads/mysql/)
4. Create a database using  
```mysql -u root -e `create database cointrader;` ```  
_This is mysql root not system root_
5. `git clone https://github.com/timolson/cointrader.git`
6. `cd cointrader`
7. Install JEP lib to local maven repo
`mvn install:install-file -Dfile=repo/org/python/pypi/jep/3.6.1/jep-3.6.1.jar -DgroupId=org.python.pypi -DartifactId=jep -Dversion=3.6.1 -Dpackaging=jar`
or if on windows
```installed JEP using pip: pip install jep (NOTE: I used the latest available version 3.6.4 - https://pypi.python.org/pypi/jep)
created repo\org\python\pypi\jep\3.6.4
copied JAR from Python site-packages (...Python36\Lib\site-packages\jep\jep-3.6.4.jar) to this directory
created repo\org\python\pypi\jep\3.6.4\jep-3.6.4.pom based on repo\org\python\pypi\jep\3.6.1\jep-3.6.1.pom - just replaced 3.6.1 with 3.6.4
changed dependency in main pom.xml:
		<dependency>
			<groupId>org.python.pypi</groupId>
			<artifactId>jep</artifactId>
			<version>3.6.4</version>
		</dependency>
```
8. Build with Maven  
`mvn`
9. _Optional:_ Create a file `cointrader.properties` in the current directory.  You may configure additional settings here, like a database username and password.  See [cointrader-default.properties](https://github.com/timolson/cointrader/blob/master/cointrader-default.properties).
10. Initialize the database with:  
`./cointrader.sh reset-database`

You're done!  Now you might want to:
* Start a process to save market data in the db:  
`./cointrader.sh save-data &`
* Run the [[Console|Console-Commands]]  
`./cointrader.sh console`

Continue to [[Run Modes]]