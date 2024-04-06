**install:**
```
sudo apt update
sudo apt install mariadb-server
```

**secure connection:**
```
sudo mysql_secure_installation
```

**create user:**
```
CREATE USER 'admin'@'%' IDENTIFIED BY 'password'; 
```
```
GRANT ALL PRIVILEGES ON *.* TO 'admin'@'%';
```
```
FLUSH PRIVILEGES;
```
**list users:**
```
SELECT User, Host FROM mysql.user;
```
**drop user:**
```
DROP USER 'username'@'host';
```
**drop user connected/active:**
```
SHOW PROCESSLIST;
```
```
KILL Id_number;
```
```
DROP USER 'username'@'localhost';
```