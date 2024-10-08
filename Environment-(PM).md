# [VS Code](https://code.visualstudio.com/)

Most of the work can be done in VS Code or in a browser. 

## Handy links

1. [Get Started](https://code.visualstudio.com/docs/getstarted/getting-started#:~:text=In%20this%20tutorial,%20you%20learn%20about%20the%20key)

# [SQLCMD](https://1drv.ms/u/s!Aq5BEHo6GlC-vME4EudlYN4BpTpDJA?e=3AeC4v)

Using SQLCMD, we can run our solution in any environment.

Introduction [video](https://youtu.be/4CPdFs74Pkg)

> Prerequisite: [Docker](https://www.docker.com/get-started/)

## Syntax

### A simple SQL database

```bash
 sqlcmd create mssql 
     --accept-eula 
```

### A database with seed data

```bash
 sqlcmd create mssql 
     --accept-eula 
     --use script.sql
```

Example script.sql

```sql
DROP TABLE IF EXISTS Users;
CREATE TABLE Users
(
  Id INT PRIMARY KEY,
  FirstName VARCHAR(50),
  LastName VARCHAR(50)
);

INSERT INTO Users 
  (Id, FirstName, LastName) 
  VALUES
  (1, "Jerry", "Nixon"),
  (2, "Yuanze", "Bao"),
  (3, "Guanlin", "Chen"),
  (4, "Sasha", "Rabeno"),
  (5, "Mingyi", "Shao"),
  (6, "Zixuan", "Wang"),
  (7, "Lutian", "Wang");
```

### A database with Data API

```bash
 sqlcmd create mssql 
     --accept-eula 
     --use script.sql
     --add-on dab
     --add-on-use dab-config.json
```