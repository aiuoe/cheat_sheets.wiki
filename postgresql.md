**install:**
```
sudo apt-get install postgresql postgresql-contrib postgresql-client libpq-dev
```

**access as postgres user:**
```
sudo -u postgres psql
```

**create database:**
```
CREATE DATABASE database_dev;
```

**create role:**
```
CREATE ROLE dba WITH SUPERUSER CREATEDB CREATEROLE LOGIN ENCRYPTED PASSWORD 'password';
```

**grant privileges to user on db:**
```
GRANT ALL PRIVILEGES ON DATABASE database_dev TO dba;
```

**for remote connections change:**
> listen_addresses = '*'
```
sudo nano /etc/postgresql/13/main/postgresql.conf
```

**update this file for connections:**
```
sudo nano /etc/postgresql/13/main/pg_hba.conf
```

> "local" is for Unix domain socket connections only

| TYPE | DATABASE | USER | ADDRESS | METHOD |
| ----------- | ----------- | ----------- | ----------- | ----------- | 
| local | all | all |  | trust |

> for remote connections add this line

| TYPE | DATABASE | USER | ADDRESS | METHOD |
| ----------- | ----------- | ----------- | ----------- | ----------- | 
| host | all | dba | all | trust |

**useful commands:**
- ?: Get a full list of psql commands, including those not listed here.
- \h: Get help on SQL commands. You can follow this with a specific command to get help with the syntax.
- \q: Quit the psql program and exit to the Linux prompt.
- \d: List available tables, views, and sequences in current database.
- \du: List available roles
- \dp: List access privileges
- \dt: List tables
- \l: List databases
- \c: Connect to a different database. Follow this by the database name.
- \password: Change the password for the username that follows.
- \conninfo: Get information about the current database and connection.