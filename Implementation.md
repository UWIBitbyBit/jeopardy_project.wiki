## Instructions to Run the Project

This project is a Maven-based Java application designed to run an interactive game through the terminal.

---

## Prerequisites

Ensure you have the following installed:

- Java Development Kit (JDK) 11 or higher
- Maven 3.6.0 or higher

---

## Runner Class

The main entry point of the application is: `src/main/java/com/bitbybit/Main.java`


This class initializes the game context and starts the interactive game runner.

---

## How to Run

You can run the project by compiling and executing the `Main` class. Sample question files are provided:

- `sample_game_CSV.csv`
- `sample_game_JSON.json`
- `sample_game_XML.xml`

### Example run using Maven

```bash
mvn clean install
mvn exec:java -Dexec.mainClass="com.bitbybit.Main"
```

The application will then prompt you to select a question file and the number of players. From there, the game will begin, enjoy!
