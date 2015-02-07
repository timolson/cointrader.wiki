1. [Install Java](http://www.oracle.com/technetwork/java/javase/downloads/index.html)
2. [Install Maven](http://maven.apache.org/download.cgi)
3. [Install MySql](http://dev.mysql.com/downloads/mysql/)
4. Create a database using  
```mysql -u root -e `create database cointrader;` ```  
_This is mysql root not system root_
5. `git clone https://github.com/timolson/cointrader.git`
6. `cd cointrader`
7. Build with Maven  
`mvn`
8. _Optional:_ Create a file `cointrader.properties` in the current directory.  You may configure additional settings here, like a database username and password.  See [cointrader-default.properties](https://github.com/timolson/cointrader/blob/master/cointrader-default.properties).
9. Initialize the database with:  
`./cointrader.sh reset-database`

You're done!  Now you might want to:
* Start a process to save market data in the db:  
`./cointrader.sh save-data &`
* Run the [[Console|Console-Commands]]  
`./cointrader.sh console`

Continue to [[Run Modes]]