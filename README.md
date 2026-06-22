# Expense Tracker

A desktop expense-tracking application built in **Java** with a **Swing** GUI, following a clean **Model–View–Controller (MVC)** architecture. Users can record transactions, import/export their data as CSV, and analyze spending over configurable time windows with interactive charts.

## Features

- **Add / delete transactions** — enter an amount and category; the transaction list and running total update automatically.
- **Input validation** — amounts are constrained to a valid range and categories to a known set, with clear error messages on invalid input.
- **CSV import & export** — open an existing transaction list from a CSV file or save the current list to disk via the File menu.
- **Spending analysis** — select a time window (e.g. last week, last month) and visualize category breakdowns and totals using [XChart](https://knowm.org/open-source/xchart/).
- **Logging** — structured logging across the controller, model, and views via [tinylog](https://tinylog.org/) for traceable application behavior.
- **Accessibility** — input fields and data tables expose accessible names/descriptions for screen-reader support.

## Architecture

The application is organized around the MVC pattern to keep responsibilities decoupled and testable:

```
src/
├── ExpenseTrackerApp.java          # application entry point
├── model/                          # data + business logic
│   ├── ExpenseTrackerModel.java    #   in-memory list of transactions, totals
│   ├── Transaction.java            #   transaction entity + timestamping
│   ├── InputValidation.java        #   amount/category validation rules
│   ├── CSVImporter.java            #   CSV -> transactions
│   ├── CSVExporter.java            #   transactions -> CSV
│   ├── TransactionExporter.java    #   export abstraction
│   └── CSVConstants.java
├── view/                           # Swing UI + visualization
│   ├── ExpenseTrackerView.java     #   main window, menus, dialogs
│   ├── DataPanelView.java          #   transaction entry + table
│   ├── AnalysisPanelView.java      #   analysis tab
│   ├── DataAnalysisTimeWindow.java #   time-window selection
│   └── DataVizUtils.java           #   chart helpers (XChart)
└── controller/
    └── ExpenseTrackerController.java # wires user actions to model/view updates
```

- **Model** — holds the transaction list and computes totals; no UI dependencies.
- **View** — renders the model and captures user interaction (Swing).
- **Controller** — translates UI events into model operations and triggers view refreshes.

## Tech stack

- **Java 21+**, **Swing**
- **JUnit 4** for testing (unit + end-to-end)
- **JaCoCo** for code-coverage reporting
- **Checkstyle** for static analysis / linting
- **XChart** for data visualization, **tinylog** for logging
- **Apache Ant** as the build tool

## Getting started

**Requirements:** JDK 21+ and Apache Ant 1.10.15+.

```bash
git clone https://github.com/MarwanHegab/expense-tracker.git
cd expense-tracker

# Compile
ant compile

# Run the app
#   macOS / Linux:
java -cp "bin:lib/xchart-3.8.8.jar:lib/tinylog-api-2.7.0.jar:lib/tinylog-impl-2.7.0.jar" ExpenseTrackerApp
#   Windows:
java -cp "bin;lib\xchart-3.8.8.jar;lib\tinylog-api-2.7.0.jar;lib\tinylog-impl-2.7.0.jar" ExpenseTrackerApp
```

## Development

```bash
ant test             # run the JUnit test suite
ant coverage.report  # generate the JaCoCo coverage report (coverage_report/index.html)
ant lint             # run Checkstyle
ant document         # generate Javadoc
ant clean            # remove generated artifacts
```

The test suite (`test/ExpenseTrackerTest.java`) includes **13 tests** spanning model unit tests (validation, add/remove, totals), CSV round-trip import/export, and end-to-end flows that drive the controller and verify view state.

## License

Released under the [MIT License](LICENSE).
