# Student Marks — Java Swing + SQL

![Java](https://img.shields.io/badge/Java-Swing-orange)
![MySQL](https://img.shields.io/badge/MySQL-JDBC-4479A1)
![Archived](https://img.shields.io/badge/status-archived-lightgrey)

A small desktop CRUD application for student marks, built with Java Swing and MySQL.
The window accepts a roll number, name, and marks, then supports save, update, and
delete operations against a `marks` table.

> **Archived:** this is an early learning project from 2020, kept read-only for
> reference.

---

## Features

- Swing form with roll number, name, and marks fields.
- Save, update, and delete actions.
- JDBC connection to a local MySQL database.
- Simple schema in `studentmarks.sql`.

## Tech stack

- Java (Swing, AWT, JDBC)
- MySQL 8 (`com.mysql.cj.jdbc.Driver`)
- Eclipse/IntelliJ project

## Database

```sql
CREATE DATABASE registrationcrud;
USE registrationcrud;

CREATE TABLE marks (
  id    INT NOT NULL PRIMARY KEY,
  name  VARCHAR(255) NOT NULL,
  marks INT NOT NULL
);
```

The script is included as `studentmarks.sql`.

## Run it

1. Create the database with `studentmarks.sql`.
2. Open `first.java` in your IDE.
3. Update the JDBC URL, user, and password in the source.
4. Compile and run `first`.

```bash
javac first.java
java first
```

## Repository contents

```
.
├── first.java        # Swing application
├── studentmarks.sql  # schema
└── output.docx       # screenshots / sample output
```

## Security note

The original source contained a hardcoded local MySQL password. It now reads the
password from the `DB_PASSWORD` environment variable and falls back to a prompt dialog
if it is not set, so no credential is stored in the source. The old password is still
present in git history — rotate it if this database is reachable.

## Author

**Rohini Koli**

- GitHub: [@Rohini341999](https://github.com/Rohini341999)

## Note

Archived educational project. No further development is planned.
