# Quick start

## Installing (Discouraged)

The library is available for download on [GitHub](https://github.com/vendro-zoo/racoon/releases/tag/v0.1.0-alpha).

After downloading the zip, extract the contents into your local
Maven repository.
The resulting folder tree should look like this:

```
.../.m2/repository/it/zoo/vendro/racoon/(version)/racoon-(version).jar
```

**NOTE:** Installing the library this way is discouraged. It is recommended
to build the library from source like explained below. It's easier and
less error-prone.

## Building (Suggested)

Since Racoon isn't currently in the Maven Central repository,
you'll need to build it and publish to your local repository.

To build the library, run the following command from the root
of the project:

```shell
./gradlew build -x tests
```

This will build only the library. The connector needs to re-imported
in the project that uses Racoon.

To publish the library to your local repository, run the following
command from the root of the project:

```shell
./gradlew publishToMavenLocal
```

## Setting up the dependencies

Now that you have the library built, you need to add the dependencies
to your project. The following snippets work for a Gradle project.

First you need to specify to Gradle that we want to also use the
local Maven repository:

```gradle
// build.gradle.kts

repositories {
    mavenCentral()
    mavenLocal()  // Add this
    maven { url = uri("https://maven.pkg.jetbrains.space/public/p/ktor/eap") }
}
```

Then you can add the dependencies to the project:

```gradle
// build.gradle.kts

dependencies {
    // The Racoon library
    implementation("it.zoo.vendro:racoon:$version")
    // Importing the mysql connector (required by racoon)
    implementation("mysql:mysql-connector-java:$version")
}
```

To find out the version of the library has been built, you can either
check the version inside Racoon `build.gradle.kts` or check the version
in you local Maven repository.

## Configuring Racoon

You need to tell Racoon how to connect to the database. To do this,
you can change the default connection settings in the `RacoonConfiguration`
object. An example may look like this:

```kotlin
// The imports could be different in your project
// Here it.zoo.vendro is absent because it's the groupId of the project
import habitat.RacoonDen
import habitat.configuration.RacoonConfiguration
import internals.configuration.ConnectionSettings

fun configureRacoon() {
    // Setting the connection settings for the database
    RacoonConfiguration.Connection.connectionSettings =
        ConnectionSettings(
            host = "localhost",  // The host of the database
            port = 3306,  // The port of the database
            database = "racoon-ktor-sample",  // The name of the database
            username = "admin",  // The username to connect to the database
            password = "admin"  // The password to connect to the database
        )
}

fun main() {
    // Call the function before using Racoon
    configureRacoon()
    
    // Use Racoon
    // ...
}
```

## Creating a manager

To create a connection to the database, you can use the `getManager` method
of `RacoonDen`. This method returns a `Connection` wrapped in a manager 
called `RacoonManager`:

```kotlin
fun main() {
    // Configuration
    // ...
    
    // Creating the connection
    RacoonDen.getManager().use { rm ->
        // Use the connection
    }
}
```

The method `use` consumes the connection and returns it to the pool when
the block has been executed. In detail, the use method commits the
transaction if the block has been executed without an exception, otherwise
executes a rollback.

## Making a select query

To perform a select query, you can use a `QueryRacoon` object. To create
one, you can use the `createQueryRacoon` method of `RacoonManager`:

```kotlin
fun main() {
    // Configuration
    // ...
    
    // Creating the connection
    RacoonDen.getManager().use { rm ->
        // Creating the query
        val query = rm.createQueryRacoon(
            "SELECT c.name, c.age FROM cat c WHERE c.color = :color"
        ).setParam("color", "black")
        
        // Defining the Cat class
        data class Cat(val name: String, val age: Int)
        
        // Executing the query and mapping the result
        val catList = query.mapToCustom { rs ->
            Cat(
                name = rs.getString("name"),
                age = rs.getInt("age")
            )
        }
    }
}
```

This example creates a raw SQL query and maps the result to a list of
user-defined objects.

The `createQueryRacoon` method returns a `QueryRacoon` object.
Some methods are common to every `Racoon`, such as `setParam` and `execute`
(in this example, `execute` is implicitly called by the `mapToCustom` method),
while others are specific to the `QueryRacoon` object, such as `mapToCustom`.

## Making an insert query

To perform an insert query, you can use a `InsertRacoon` object. To create one,
you can use the `createInsertRacoon` method of `RacoonManager`:

```kotlin
fun main() {
    // Configuration
    // ...
    
    // Creating the connection
    RacoonDen.getManager().use { rm ->
        // Creating the query
        val query = rm.createInsertRacoon(
            "INSERT INTO cat (name, age, color) VALUES (:name, :age, :color)"
        ).setParam("name", "Mimi")
            .setParam("age", 3)
            .setParam("color", "black")
            .execute() // Executing the query
    }
}
```