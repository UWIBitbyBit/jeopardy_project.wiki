# Design

***

## Design Patterns
This Jeopardy Java Project leverages several object-oriented design patterns to ensure a flexible and maintainable architecture.

_The following patterns include:_
* **Strategy Pattern**- for report generation
* **State Pattern**- for managing game states (intro/playing/finished)
* **Factory Pattern**- for loading questions from different file types(CSV/JSON/XML)
* **Observer**- for process mining logs

### 1. Strategy Pattern 

* **Justification:** The application needs to generate game summary reports in various formats (PDF, TXT, DOCX). Using the Strategy pattern allows the reporting logic to be encapsulated in separate classes, making it easy to add new report formats without modifying the core `ReportGenerator` class.
* **Usage:**
  * `ReportStrategy` (interface): Defines the common interface for all report generation algorithms.
  * `PdfReportStrategy`, `TextReportStrategy`, `DocxReportStrategy` (concrete strategies): Implement the `ReportStrategy` interface to provide specific report generation logic for each format.
  * `ReportGenerator` (context): Holds a reference to a `ReportStrategy` object and delegates the report generation task to it. The `ReportGenerator` can switch strategies at runtime allowing for dynamic and maintainable code.



### 2. Factory Method Pattern 

* **Justification:** Game content can be loaded from different file formats (CSV, JSON, XML). The Factory Method pattern provides a way to create `QuestionLoader` objects without specifying the exact class of object that will be created until runtime. This is beneficial because in the code is now able to handle future implementation of other file types without needing to further modify pre-existing game logic, keeping in line mainly with the Open/Closed Principle.  

* **Usage:**
  * `QuestionLoader` (interface): Defines the interface for loading questions.
  * `QuestionLoaderFactory` (creator): Declares the factory method `createQuestionLoader()`, which returns an object of type `QuestionLoader`.
  * `CSVQuestionLoaderFactory`, `JSONQuestionLoaderFactory`, `XMLQuestionLoaderFactory` (concrete creators): Override the factory method to return instances of `CSVQuestionLoader`, `JSONQuestionLoader`, and `XMLQuestionLoader` respectively.



### 3. State Pattern

* **Justification:** The game progresses through distinct states (Intro, Playing, Finished), and the behavior of the game changes depending on its current state. The State pattern allows an object to alter its behavior when its internal state changes, making the game context appear to change its class.
* **Usage:**
  * `GameState` (interface): Defines the interface for all concrete game states, including methods like `displayState()`, `executeState()`, and `changeState()`.
  * `IntroState`, `PlayingState`, `FinishedState` (concrete states): Implement the `GameState` interface, each handling specific behaviors and transitions for their respective game phases.
  * `GameContext` (context): Maintains an instance of a `GameState` subclass that defines the current state of the game. It delegates state-specific requests to the current `GameState` object.



### 4. Observer Pattern 

* **Justification:** The application must capture all user interactions and system actions to support process mining. The Observer pattern provides the needed one-to-many notification mechanism, allowing the event source to remain decoupled from the logging system. This ensures that `CSVLoggingObserver` automatically receives every` GameEvent`, maintaining complete and accurate logs without scattering logging logic throughout the codebase.
* **Usage:**
  * `ObservableGame` (abstract subject): Defines the interface for attaching and detaching observers.
  * `GameContext` (concrete subject): Extends `ObservableGame` and maintains a list of `GameObserver` objects. It notifies all registered observers when a `GameEvent` occurs within the game.
  * `GameObserver` (interface): Defines the update interface for objects that should be notified of changes in the subject.
  * `CSVLoggingObserver` (concrete observer): Implements the `GameObserver` interface and reacts to `GameEvent` notifications by writing event data to a CSV log file.
  * `GameEvent` (event objects): Various classes (e.g., `StartGameEvent`, `QuestionAnsweredEvent`) represent specific events that occur in the game.


***

## SOLID Principles Application
This project is also heavily focused on the maintenance of SOLID principles throughout. Below are a few examples of the implementation of each:

### 1. Single Responsibility Principle (SRP)

* **Application:** Each class and module in the project is designed to have only one reason to change.
  * `QuestionLoader` implementations are solely responsible for loading questions from a specific file format.
  * `ReportStrategy` implementations are solely responsible for generating reports in a particular format.
  * `GameEvent` classes are responsible for encapsulating specific game events.
  * `Player` class manages player-specific data and score.
* _**Benefit:** Reduces coupling and increases cohesion, making the codebase easier to understand, test, and modify._

### 3. Liskov Substitution Principle (LSP)

* **Application:** Subtypes must be substitutable for their base types without altering the correctness of the program.
  * Any `ReportStrategy` implementation can be used interchangeably by the `ReportGenerator`.
  * Any `QuestionLoader` implementation can be used by the game to load questions, regardless of the specific file format.
  * Any `GameState` implementation can be handled by the `GameContext`.
* _**Benefit:** Ensures that polymorphism works as expected, leading to more robust and predictable behavior._

### 4. Interface Segregation Principle (ISP)

* **Application:** Clients should not be forced to depend on interfaces they do not use.
  * The project uses several small, focused interfaces: `GameState`, `QuestionLoader`, `ReportStrategy`, `GameObserver`, and `GameEvent`. These interfaces define only the methods relevant to their specific responsibilities.
_* **Benefit:** Prevents "fat" interfaces, reducing the impact of changes and making the system more flexible._

### 5. Dependency Inversion Principle (DIP)

* **Application:** High-level modules should not depend on low-level modules. Both should depend on abstractions. Abstractions should not depend on details. Details should depend on abstractions.
  * `GameContext` (high-level) depends on the `GameState` interface (abstraction) rather than concrete state implementations (low-level).
  * `ReportGenerator` (high-level) depends on the `ReportStrategy` interface (abstraction) rather than concrete report strategies (low-level).
  * `GameContext` (high-level) depends on `GameObserver` (abstraction) for logging, not directly on `CSVLoggingObserver`.
* _**Benefit:** Decouples modules, making the system more modular, testable, and easier to refactor._




