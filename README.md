# JavaFX Media Player Project

A Java 17 / JavaFX project repository containing media-player UI and controller code, along with account-related views and SQLite database utility code.

## UI / UX preview

![Media Player UI preview](assets/media-player-ui-preview.svg)

*Conceptual UI preview based on the available JavaFX controller controls. This is not a screenshot of a running application.*

## Application structure

![JavaFX Media Player architecture](assets/media-player-architecture.svg)

*High-level repository overview based on the files currently present. It illustrates intended component relationships, not a verified runtime trace.*

## Technology

- Java 17
- JavaFX Controls, FXML and Media
- SQLite JDBC
- Maven

## Repository contents

- `Media.java` — media-related model code.
- `MediaPlayerController.java` — media-player controller.
- `LoginController.java` — login controller.
- `SignupView.fxml` — signup interface layout.
- `DatabaseUtil.java` — database utility code.
- `pom.xml` — Maven dependencies and JavaFX plugin configuration.
- `assets/media-player-architecture.svg` — architecture diagram.
- `assets/media-player-ui-preview.svg` — conceptual UI preview.

## Build configuration

The Maven configuration declares JavaFX 17 and SQLite JDBC. It also declares the JavaFX entry point as `com.mediaplayer.Main`.

**Important:** A matching `Main.java` / `com.mediaplayer.Main` entry-point file is not present in the repository root listing at the time this README was updated. The project may therefore need its missing application bootstrap class and package/folder structure before it can be launched successfully.

## Build

Install JDK 17 and Maven, then run:

```bash
mvn clean package
```

To launch through the configured JavaFX Maven plugin after the entry point is available:

```bash
mvn javafx:run
```

## Status

This README documents the files currently visible in the repository. Build and runtime behaviour have not been independently verified.
