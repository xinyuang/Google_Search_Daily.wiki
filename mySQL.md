Setup mySQL

`mysql -u root -p`

`CREATE DATABASE google_search_daily`

`CREATE USER 'admin'@'localhost' IDENTIFIED BY 'flag';`

`USE google_search_daily`

Once you are logged in to mysql, grant privileges to the user test (remember to change password)

`GRANT ALL PRIVILEGES ON google_search_daily.* TO 'admin'@'%' identified by 'flag';`

`FLUSH PRIVILEGES;`


For mySql Version > 8:
use: `mysql> GRANT ALL PRIVILEGES ON *.* TO 'root'@'%' WITH GRANT OPTION;` to grand privileges.