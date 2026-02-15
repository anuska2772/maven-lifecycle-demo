# Maven Clean & Site Lifecycle Practical

## Clean Lifecycle
The Clean Lifecycle is responsible for cleaning the project.

Command:
mvn clean

It removes the target directory and all compiled files.

Phases:
- pre-clean
- clean
- post-clean

Purpose:
To delete previously generated build files.

---

## Default Lifecycle
The Default Lifecycle handles building and deploying the project.

Commands:
mvn compile
mvn package
mvn install
mvn deploy

Important Phases:
- validate
- compile
- test
- package
- verify
- install
- deploy

Purpose:
To build and package the project into a distributable format like JAR or WAR.
