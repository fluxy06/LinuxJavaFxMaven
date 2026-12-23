# Traffic Police | JavaFX Maven version

A coursework version of a JavaFX desktop application for traffic-police records, organized as a Maven project.

## Scope

- Views and classes for vehicle-owner information, accidents and vehicle-number status.
- Database access through the PostgreSQL JDBC driver.
- Maven build, JavaFX libraries and FXML resources.

## Technology

Java 23 · JavaFX 23.0.1 · Maven · PostgreSQL.

## Development

Import `pom.xml` into an IDE with Java 23. Create a local database and configure the application for it. Review the JavaFX plugin's main-class setting before attempting to launch the UI; the configured class does not match the visible `Main.java` package in this snapshot.

## Database configuration

Before running, supply `DB_URL` (JDBC PostgreSQL URL), `DB_USER` and `DB_PASSWORD` in the Java process environment, e.g. through your IDE run configuration. Do not commit or log database credentials.
