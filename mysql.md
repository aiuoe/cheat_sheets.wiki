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

---
**list users:**
```
SELECT User, Host FROM mysql.user;
```

---
***drop user:***
```
DROP USER 'username'@'host';
```