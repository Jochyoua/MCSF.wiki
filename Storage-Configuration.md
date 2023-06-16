Sure! Here's an eye-catching documentation for the `storage.yml` configuration in MCSF:

# MCSF Storage Configuration Documentation

The `storage.yml` file is a crucial component of MCSF that allows you to configure the storage settings for your chat filtering system. It defines the database connection details and query information required for MCSF to store and retrieve data efficiently. Let's dive into the key sections of the `storage.yml` file:

## `storage_information`

This section contains the general storage information such as the SQL flavor, username, password, database name, port, and maximum pool size. These settings determine the connection details for the database.

Example:
```
storage_information:
  sql-flavor: sqlite
  username: root
  password: password
  database-name: my-database
  port: 3306
  max-pool-size: 5
```

## `query_information`

This section defines the queries used for different operations in MCSF. It provides the necessary SQL queries for handling blacklist, whitelist, regex patterns, user management, and other essential functionalities.

Example:
```
query_information:
  MysqlQuery:
    mysql-url: jdbc:mysql://{host}:{port}/{database}?useUnicode=true&characterEncoding=utf8&autoReconnect=true
    mysql-driver-class: org.mariadb.jdbc.Driver
    ...
  SqliteQuery:
    sqlite-url: jdbc:sqlite:plugins\MCSF\database.db
    sqlite-driver-class: org.sqlite.JDBC
    ...
```

The above example demonstrates the configuration for both MySQL and SQLite databases. You can customize the query settings based on your chosen database.

---

Ensure that you provide accurate and valid information for each section of the `storage.yml` file to establish a reliable and efficient connection to your chosen database. With proper configuration, MCSF can seamlessly store and retrieve data to power your chat filtering system effectively.

> **Note:** Make sure to follow the appropriate format and syntax guidelines while editing the `storage.yml` file. Incorrect configurations can lead to connectivity issues or unexpected behavior.