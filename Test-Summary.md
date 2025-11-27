# Test Summary


## Test Suite
The project includes a comprehensive test suite using JUnit 5 to ensure the correctness and reliability of the application. The tests cover various aspects of the game, including:

*   **Game State Transitions:** These tests verify that the game correctly transitions between its different states (e.g., introduction, playing, finished) and that the behavior of the game context changes appropriately with each state.
    *   **`FinishedStateTest`:** `testDisplayState`, `testExecuteStateWithoutReport`, `testExecuteStateWithTextReport`, `testExecuteStateWithInvalidReportFormat`, `testChangeState`, `testGameContextIntegration`
    *   **`GameContextTest`:** `testInitialState`, `testSetState`, `testRunGame`, `testNotifyObservers`, `testRemoveObserver`
    *   **`IntroStateTest`:** `testDisplayState`, `testExecuteStateSuccessfulLoading`, `testExecuteStateEmptyFile`, `testChangeState`, `testExecuteStateWithInvalidFileFormat`
    *   **`PlayingStateTest`:** `testDisplayState`, `testExecuteStateWithValidQuestions`, `testExecuteStateWithMultiplePlayers`, `testChangeState`, `testScoreCalculationCorrectAnswer`, `testScoreCalculationIncorrectAnswer`, `testNoQuestionsLoaded`, `testGameEventNotifications`, `testQuitGameMidway`, `testPlayerCountValidation`, `testPlayerCountMaximum`, `testDefaultPlayerName`

***

*   **Question Loading:** These tests ensure that the application can correctly load questions from various file formats (CSV, JSON, XML) and handles scenarios like empty files or invalid formats gracefully.
    *   **`GameFlowIntegrationTest`:** `testLoadQuestionsFromCSV`
    *   **`IntroStateTest`:** `testExecuteStateSuccessfulLoading`, `testExecuteStateEmptyFile`, `testExecuteStateWithInvalidFileFormat`

***

*   **Player Management:** These tests cover the functionality related to players, including their creation, score tracking, and how they interact with the game.
    *   **`GameContextTest`:** `testNotifyObservers`, `testRemoveObserver`
    *   **`PlayingStateTest`:** `testExecuteStateWithValidQuestions`, `testExecuteStateWithMultiplePlayers`, `testScoreCalculationCorrectAnswer`, `testScoreCalculationIncorrectAnswer`, `testPlayerCountValidation`, `testPlayerCountMaximum`, `testDefaultPlayerName`

***

*   **Question Board Logic:** These tests validate the core mechanics of the question board, such as selecting questions, marking them as answered, and ensuring correct score updates.
    *   **`GameFlowIntegrationTest`: **`testMultipleRoundsGameFlow`, `testNoQuestionsGameFlow`, `testPlayerScoreSorting`, `testQuestionBoardClearing`
    *   **`PlayingStateTest`:** `testScoreCalculationCorrectAnswer`, `testScoreCalculationIncorrectAnswer`

***

*   **Integration Tests:** These are end-to-end tests that simulate a full game flow, verifying the interactions between different components and ensuring the overall application behaves as expected.
    *   **`GameFlowIntegrationTest`:** `testFullGameFlowSinglePlayer`, `testFullGameFlowMultiplePlayers`, `testGameStateTransitions`, `testEventLogging`, `testIncorrectAnswerPenalty`, `testMultipleRoundsGameFlow`, `testNoQuestionsGameFlow`, `testPlayerScoreSorting`, `testQuestionBoardClearing`


The test files are located in the `src/test/java/com/bitbybit/` directory.


## Running Tests
To run the tests, navigate to the project root directory and execute the following Maven command:
```bash
mvn test
```


## Test Results


The following is the summary of the test results from running `mvn test`:


```
[INFO] Results:
[INFO]
[INFO] Tests run: 69, Failures: 0, Errors: 0, Skipped: 0
[INFO]
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time:  2.835 s
[INFO] Finished at: 2025-11-26T21:15:33-04:00
[INFO] ------------------------------------------------------------------------
``
