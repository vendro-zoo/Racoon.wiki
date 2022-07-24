# Configuration

Configuring Racoon is done by setting the fields inside the `RacconConfiguration` object.

Inside this object there are other nested objects:
- `Connection`: Contains the connection settings
- `Naming`: Contains the settings used to name the tables and the columns
- `Casting`: Contains the settings used to cast the result of the queries into entities,
parameter conversions and all the other conversions.

## Connection settings

To configure the connection settings, you need to set the `connectionSettings` field:

```kotlin
RacoonConfiguration.Connection.connectionSettings =
    ConnectionSettings(
        host = "localhost",  // The host of the database
        port = 3306,  // The port of the database
        database = "racoon-ktor-sample",  // The name of the database
        username = "admin",  // The username to connect to the database
        password = "admin"  // The password to connect to the database
    )
```
List of connection settings:
- `protocol`: The protocol used to connect to the database.
Currently, only supported sytax is MySQL. The default value is `mysql`.
- `host`: The host of the database. The default value is `localhost`.
- `port`: The port of the database. The default value is `3306`.
- `database`: The name of the database. The default value is `test`.
- `username`: The username to connect to the database. There is no default value.
- `password`: The password to connect to the database. There is no default value.
- `connectionTimeout`: The timeout in milliseconds considered while connecting to the database.
The default value is `100`.
[See more (MySQL reference)](https://dev.mysql.com/doc/connector-j/8.0/en/connector-j-connp-props-networking.html#cj-conn-prop_connectTimeout).
- `socketTimeout`: The timeout in milliseconds considered while waiting for the database to respond.
The default value is `2000`.
[See more (MySQL reference)](https://dev.mysql.com/doc/connector-j/8.0/en/connector-j-connp-props-networking.html#cj-conn-prop_socketTimeout).
- `idleTimeout`: The TTL in seconds of a connection that is idle and is not making any requests.
The default value is `30`.
[See more (MySQL reference)](https://dev.mysql.com/doc/refman/8.0/en/server-system-variables.html#sysvar_wait_timeout).
- `maxManagers`: The maximum number of managers that can be used at any given time.
If the value is 0, then an unlimited number of managers can be used. The default value is `0`.
- `maxPoolSize`: The maximum number of connections that can be stored in the pool for later use.
The default value is `10`.

## Naming settings

There are three settings that can be used to name the tables and the columns:

### Table names

When Racoon creates a query for you, it needs a way to convert the class name into a table name.
This is done by calling the lambda function `tableNameMapper`.

By default, the table name is the same as the class name.

```kotlin
// tableNameMapper: (String) -> String

// Default implementation
RacoonConfiguration.Naming.tableNameMapper = { className -> className }
```

Other built-in mappers are defined inside the `NameMapper` object:
- `lowerSnakeCase`: Converts a camelCase string to snake_case 
- `upperSnakeCase`: Converts a camelCase string to UPPER_SNAKE_CASE.
- `lowercase`: Converts the string to lowercase.
- `uppercase`: Converts the string to UPPERCASE.
- `camelCase`: Converts a snake_case string to camelCase. 
- `upperCamelCase`: Converts a snake_case string to UpperCamelCase.

### Table aliases

A table alias is a temporary name assigned to a table inside a query.

Example:
```mysql
SELECT c.*  # c is the table alias
FROM Cat c  # The table name is `Cat`
WHERE c.name = 'Tom'
```

By default, the table alias is the same as the class name, and as such changing
the default is strongly recommended.

```kotlin
// tableAliasMapper: (String) -> String

// Default implementation
RacoonConfiguration.Naming.tableAliasMapper = { className -> className }
```

Other built-in mappers are defined inside the `TableAliasMapper` object:
- `onlyUpperToLower`: Extracts only the uppercase letters from the given string,
and converts the resulting string to lowercase. (Recommended)
- `onlyUpper`: Extracts only the uppercase letters from the given string.

When creating a query, the table alias must match with the result of the `tableAliasMapper` function.
If it is not possible (for example, if different classes have the same table alias),
when using a `QueryRacoon`, which is used for SELECT queries, it is possible to override the table alias:

```kotlin
RacoonDen.getManager().use { rm ->
    rm.createQueryRacoon(
        "SELECT ca.* FROM Cat ca WHERE ca.name = 'Tom'"
    ).setAlias(Cat::class, "ca")  // Override the generated table alias
        .mapToClass<Cat>()
}
```

### Column names

When mapping the result of a query to a class, Racoon needs to know the name of the columns.
This is done by calling the lambda function `columnNameMapper`.

By default, the column name is the same as the field name.

```kotlin
// columnNameMapper: (String) -> String

// Default implementation
RacoonConfiguration.Naming.columnNameMapper = { fieldName -> fieldName }
```

Other built-in mappers are defined inside the `NameMapper` object (see above).