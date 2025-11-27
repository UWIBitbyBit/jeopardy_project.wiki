# Runner Class

The main entry point for the application is `src/main/java/com/bitbybit/Main.java.` This class initializes the game context and starts the interactive game runner.

# How to Run
To run the application, compile and execute the Main class. You can use the provided sample question files: `sample_game_CSV.csv, sample_game_JSON.json`, and `sample_game_XML.xml`.

_**Example (using Maven):**_

`mvn clean install`

`mvn exec:java -Dexec.mainClass="com.bitbybit.Main"`

The application will then prompt you to select a question file and the number of players.