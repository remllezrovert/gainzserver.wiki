# Home - LibreGainz Server Project

Welcome to the **LibreGainz Server** project documentation! This Wiki provides detailed information about the project structure, configuration files, and various components of the project. Below, you’ll find an overview of the key sections of the codebase.

## Table of Contents

| Item       | Link                                                            |
|------------|-----------------------------------------------------------------|
| gradle/wrapper     | [Go to gradle-wrapper](#gradle-wrapper)                 |
| src/main/java/com/libregainz/server/config     | [Go to config](#config)      |
| src/main/java/com/libregainz/server/controller | [Go to controller](#controller)|
| src/main/java/com/libregainz/server/discord    | [Go to discord](#discord)    |
| src/main/java/com/libregainz/server/dto        | [Go to dto](#dto)            |
| src/main/java/com/libregainz/server/model      | [Go to model](#model)        |
| src/main/java/com/libregainz/server/repo       | [Go to repo](#repo)          |
| src/main/java/com/libregainz/server/response   | [Go to response](#response)  |
| src/main/java/com/libregainz/server/service    | [Go to service](#service)    |
| src/main/java/com/libregainz/server/ServerApplication.java | [Go to ServerApplication](#serverapplication) |
| src/main/resources/application.properties      | [Go to application.properties](#applicationproperties)|
| src/main/resources/schema.sql                 | [Go to schema.sql](#schema.sql)|
| src/test/java/com/libregainz/server/ServerApplicationTests.java | [Go to ServerApplicationTests](#serverapplicationtests) |
| .gitignore          | [Go to .gitignore](#gitignore)                         |
| build.gradle        | [Go to build.gradle](#buildgradle)                     |
| gainzserver.log     | [Go to gainzserver.log](#gainzserverlog)               |
| gradlew             | [Go to gradlew](#gradlew)                              |
| gradlew.bat         | [Go to gradlew.bat](#gradlewbat)                       |
| settings.gradle     | [Go to settings.gradle](#settingsgradle)               |

---

## gradle-wrapper
The `gradle/wrapper` folder contains the following files:
- **gradle-wrapper.jar**: The Gradle wrapper JAR file.
- **gradle-wrapper.properties**: Properties file for the Gradle wrapper.

---

## config
The `config` folder contains the configuration files that define the application settings and security configurations.

---

## controller
The `controller` folder contains the REST controllers which handle incoming HTTP requests and return appropriate responses.

---

## discord
The `discord` folder likely contains integration code for Discord, handling the Discord API or webhooks.

---

## dto
The `dto` folder contains Data Transfer Objects, which are simple objects used to pass data between layers in the application.

---

## model
The `model` folder contains the application's data models, representing the entities in your database.

---

## repo
The `repo` folder contains repository interfaces that handle data access logic and interact with the database.

---

## response
The `response` folder likely contains classes for handling API responses, wrapping the data sent back to the client.

---

## service
The `service` folder contains the service classes that implement business logic for the application.

---

## ServerApplication
The `ServerApplication.java` file is the main entry point for the Spring Boot application.

---

## application.properties
The `application.properties` file holds the configuration settings for the Spring Boot application.

---

## schema.sql
The `schema.sql` file contains the SQL schema definition used to create the necessary tables in the database.

---

## ServerApplicationTests
The `ServerApplicationTests.java` file contains unit and integration tests for the `ServerApplication`.

---

## .gitignore
The `.gitignore` file specifies which files and directories should be ignored by Git version control.

---

## build.gradle
The `build.gradle` file is the configuration file for Gradle, specifying dependencies, plugins, and build tasks.

---

## gainzserver.log
The `gainzserver.log` file stores log outputs from the server.

---

## gradlew
The `gradlew` file is the Gradle wrapper script for Linux/macOS environments.

---

## gradlew.bat
The `gradlew.bat` file is the Gradle wrapper script for Windows environments.

---

## settings.gradle
The `settings.gradle` file specifies Gradle settings, such as the root project name.

---

Feel free to explore the sections above to get detailed information on each component of the LibreGainz Server project.
