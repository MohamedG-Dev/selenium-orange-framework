# OrangeHRM Selenium Java Test Automation Framework

A scalable, data-driven UI + API + DB test automation framework for the [OrangeHRM](https://opensource-demo.orangehrmlive.com/) application. It is built on **Java 21, Selenium WebDriver 4, TestNG and Maven**, and supports **thread-safe parallel execution, cross-browser testing on Selenium Grid (Docker), rich Extent reporting and a Jenkins CI/CD pipeline**.

---

## 1. What is this framework?

A **hybrid framework** combining:

- **Page Object Model (POM)**: UI locators and page actions live in page classes, never in tests.
- **Action wrapper layer (`ActionDriver`)**: every Selenium interaction goes through one class that adds explicit waits, logging and error handling.
- **Data-driven testing**: test data lives in Excel and is fed to tests through TestNG DataProviders.
- **Layered validation**: UI tests, REST API tests and database verification tests share the same base, reporting and listener infrastructure.

The design keeps tests short and readable. A UI change means updating one page class, and a new test case can often be added with just an extra Excel row.

---

## 2. Tech Stack

| Tool | Version | Purpose |
|---|---|---|
| Java | 21 | Language |
| Selenium WebDriver | 4.54.0 | Browser automation (local and RemoteWebDriver) |
| TestNG | 7.12.0 | Test runner, DataProviders, listeners, parallel execution |
| Maven | n/a | Build and dependency management, Surefire runs the suite |
| Apache POI (poi, poi-ooxml) | 6.0.0 | Excel data reading |
| REST Assured | 6.3.0 | API testing |
| MySQL Connector/J | 26.10.0 | Database verification tests |
| ExtentReports | 5.1.2 | HTML execution reports |
| Log4j2 (api, core) | 2.26.1 | Logging |
| Commons IO | 2.22.0 | File utilities (e.g. screenshots) |
| Docker Compose | n/a | Selenium Grid (hub + Chrome, Firefox, Edge nodes) |
| Jenkins | n/a | CI/CD pipeline |

---

## 3. Key Features

- **Page Object Model** with a reusable `ActionDriver` for clicks, typing, waits, dropdowns, alerts, frames, windows, mouse actions and JavaScript helpers
- **Cross-browser**: Chrome, Edge and Firefox, selected through the TestNG `browser` parameter
- **Local or Selenium Grid execution**, switched by a single config flag (`seleniumGrid`)
- **Headless mode** support for CI
- **Thread-safe parallel execution** using `ThreadLocal` for `WebDriver`, `ActionDriver` and `SoftAssert`
- **Data-driven tests** from `TestData.xlsx`, returned as arrays or header-keyed maps
- **Retry mechanism**: failed tests are retried automatically; a listener attaches the retry analyzer to every test, so tests need no extra annotation
- **ExtentReports** with step logs and screenshots on pass and fail; API tests get API-specific log entries instead of screenshots
- **Log4j2 logging**, with normal logs and error logs split into separate files
- **API and DB validation** tests alongside UI tests
- **Dockerised Selenium Grid** and a **Jenkins pipeline** with HTML report publishing and email notifications

---

## 4. Project Structure

```
OrangeHRM
├── .settings/                          # Eclipse IDE settings
├── docker/
│   └── docker-compose.yml              # Selenium Grid: hub + Chrome/Firefox/Edge nodes
├── logs/
│   ├── app.log                         # INFO/DEBUG/TRACE logs
│   └── error.log                       # ERROR/FATAL logs only
├── src/
│   ├── main/
│   │   ├── java/com/orangehrm/
│   │   │   ├── actionDriver/
│   │   │   │   └── ActionDriver.java   # Selenium action wrapper
│   │   │   ├── base/
│   │   │   │   └── BaseClass.java      # Config loading, browser setup/teardown
│   │   │   ├── listeners/
│   │   │   │   └── TestListener.java   # TestNG listener + retry hookup
│   │   │   ├── pages/
│   │   │   │   ├── LoginPage.java
│   │   │   │   └── HomePage.java
│   │   │   └── utilities/
│   │   │       ├── ApiUtility.java
│   │   │       ├── DatabaseManager.java
│   │   │       ├── DataProviders.java
│   │   │       ├── ExcelReader.java
│   │   │       ├── ExtentManager.java
│   │   │       ├── LoggerManager.java
│   │   │       └── RetryAnalyzer.java
│   │   └── resources/
│   │       ├── config.properties       # Environment/browser configuration
│   │       └── log4j2.xml              # Logging configuration
│   └── test/
│       ├── java/com/orangehrm/tests/
│       │   ├── LoginPageTest.java
│       │   ├── HomePageTest.java
│       │   ├── ApiTest.java
│       │   ├── DatabaseVerificationTest.java
│       │   ├── DummyTest.java
│       │   └── DummyTest2.java
│       └── resources/
│           ├── testng.xml              # Suite definition (run entry point)
│           ├── testdata/
│           │   └── TestData.xlsx       # Excel test data
│           ├── extentReport/
│           │   └── ExtentReport.html   # Generated Extent report
│           └── screenshots/            # Auto-captured screenshots (sample below)
│               ├── verifyInvalidLogin_2026-12-01_09-45-57.png
│               ├── verifyLoginTest_2026-12-01_09-46-17.png
│               ├── verifyOrangeHRMLogo_2026-12-01_09-46-42.png
│               └── ...
├── target/                             # Maven build output (generated)
├── test-output/                        # TestNG default reports (generated)
├── Jenkinsfile                         # CI/CD pipeline
├── pom.xml                             # Maven dependencies and Surefire config
├── .classpath / .project               # Eclipse project metadata
├── .gitignore
└── README.md
```

---

## 5. Component Reference

### 5.1 Root-level files

| File / Folder | What it does |
|---|---|
| `pom.xml` | Declares all dependencies and sets Java 21. Configures the Surefire plugin to run the suite from `src/test/resources/testng.xml`. |
| `Jenkinsfile` | Declarative pipeline that starts the Grid, checks out code, builds, runs tests, stops the Grid, publishes the Extent report and sends email notifications. |
| `docker/docker-compose.yml` | Defines a Selenium Grid 4.54.0: one hub and Chrome, Firefox and Edge nodes. |
| `logs/` | Runtime log output written by Log4j2. |
| `target/`, `test-output/` | Generated by Maven and TestNG; safe to delete and rebuild. |
| `.classpath`, `.project`, `.settings/` | Eclipse IDE metadata. |

### 5.2 Core framework classes (`src/main/java`)

| Class | Responsibility |
|---|---|
| **`BaseClass`** | Parent of every test class. `@BeforeSuite` loads `config.properties`. `@BeforeMethod` (receives the `browser` parameter from `testng.xml`) launches the browser and navigates to the app URL. `@AfterMethod` quits the browser and clears thread state. It holds `ThreadLocal<WebDriver>`, `ThreadLocal<ActionDriver>` and `ThreadLocal<SoftAssert>`, so parallel threads never share a browser. In Grid mode it creates a `RemoteWebDriver` against `gridUrl`; otherwise it launches Chrome, Edge or Firefox locally with optional headless options. Also exposes `getDriver()`, `getActionDriver()`, `getProp()`, `getSoftAssert()` and a `staticWait()` helper. |
| **`ActionDriver`** | The reusable Selenium wrapper. Waits are built in, with explicit waits for clickable and visible elements, so tests never call raw Selenium. Methods include `click`, `enterText`, `getText`, `compareText`, `isDisplayed`, `scrollToElement`, `waitForPageLoad`, dropdown helpers (`selectByVisibleText`, `selectByVisibleValue`, `selectByIndex`, `getDropdownOptions`), JavaScript helpers (`clickByJavaScriptExecutor`, `scrolltoBottom`, `highlightElementJS`, `applyBorder`), window/frame/alert handling, mouse actions (`moveToElement`, `dragAndDrop`, `doubleClick`, `rightClick`), `uploadFile`, `clearText` and others. It also builds readable element descriptions for log messages. |
| **`TestListener`** | Implements `ITestListener` and `IAnnotationTransformer`. On start it creates the Extent test entry; on pass or fail it logs the result with a screenshot for UI tests (API tests are detected by class name and logged without a screenshot); on skip it logs the skip. It initialises Extent at suite start and flushes it at the end. Its annotation transformer attaches `RetryAnalyzer` to every `@Test`. |
| **`LoggerManager`** | Factory for Log4j2 loggers used across the framework. |
| **`ExtentManager`** | Manages the ExtentReports instance and per-thread test entries. Provides step logging, screenshot logging (pass and fail), API-specific logging and skip logging. Drivers are registered with it at browser launch so screenshots can be captured. |
| **`RetryAnalyzer`** | TestNG `IRetryAnalyzer` that re-runs failed tests, reducing noise from flaky failures. |
| **`ExcelReader`** | Apache POI reader. `getSheetData` returns rows as `List<String[]>`; `getSheetDataAsMap` returns each row as a header-keyed `Map<String,String>`. Uses `DataFormatter` so numbers, text and dates read consistently, and handles blank cells without shifting columns. |
| **`DataProviders`** | TestNG `@DataProvider` methods (`validLoginData`, `inValidLoginData`, `dbValidLoginData`) that read `TestData.xlsx` through `ExcelReader`. |
| **`ApiUtility`** | REST Assured helper methods used by API tests. |
| **`DatabaseManager`** | Opens MySQL connections and runs queries for database verification tests. |

### 5.3 Page Objects (`pages`)

| Class | Responsibility |
|---|---|
| **`LoginPage`** | Locators and actions for the login screen: `loginApplication(username, password)`, `errorMessageDisplayed()`, `getText()`, `verifyErrorMessage(expected)`. Gets its `ActionDriver` from `BaseClass`, so it is automatically thread-safe. |
| **`HomePage`** | Post-login actions such as verifying the Admin tab and logging out. |

Page classes hold locators and actions only. Assertions stay in the tests.

### 5.4 Test Classes (`src/test/java`)

| Class | Purpose |
|---|---|
| **`LoginPageTest`** | Valid login (Excel-driven), invalid login with error-message validation (Excel-driven), and a DB-driven login test against a local OrangeHRM instance. The DB-driven test is disabled by default and should only be enabled when the local app is running on XAMPP. |
| **`HomePageTest`** | Home page checks, including logo verification. |
| **`ApiTest`** | REST API tests using `ApiUtility`. |
| **`DatabaseVerificationTest`** | Employee search validated against the database. |
| **`DummyTest`, `DummyTest2`** | Sample classes useful for validating parallel execution and the suite setup. |

### 5.5 Resources

| File | Purpose |
|---|---|
| **`testng.xml`** | Suite definition: which classes run, the `browser` parameter per `<test>` block, and the registered listener. Its output appears in the surefire reports as separate Chrome and Edge runs. |
| **`config.properties`** | Central configuration (see below). |
| **`log4j2.xml`** | Console output plus two files: `logs/app.log` (below ERROR) and `logs/error.log` (ERROR and FATAL). Logger level is TRACE for the `com.orangehrm` package. |
| **`TestData.xlsx`** | Excel data source for the DataProviders. |
| **`extentReport/ExtentReport.html`** | Generated Extent report. |
| **`screenshots/`** | Screenshots named `<testName>_<yyyy-MM-dd_HH-mm-ss>.png`. |

### 5.6 Configuration keys (`config.properties`)

| Key | Meaning |
|---|---|
| `url` | OrangeHRM public demo login URL |
| `local_url` | Local OrangeHRM instance URL (used by DB-driven tests) |
| `browser` | Default browser |
| `headless` | `true` or `false` for headless execution |
| `username`, `password` | Application login credentials |
| `implicitWait` | Implicit wait in seconds |
| `webdriverWait` | Explicit wait timeout in seconds |
| `seleniumGrid` | `true` runs on the Grid; `false` runs locally |
| `gridUrl` | Selenium Grid hub URL |

---

## 6. Execution Flow

```
mvn test
   │
   ▼
Surefire loads src/test/resources/testng.xml
   │
   ▼
TestListener.onStart → ExtentManager.getReporter()
   │
   ▼
@BeforeSuite  → BaseClass.loadConfig()
   │
   ▼
@BeforeMethod → launch browser (Grid or local)  → ThreadLocal WebDriver
               → create ActionDriver              → ThreadLocal ActionDriver
               → navigate to application URL
   │
   ▼
Test method
   → DataProvider (ExcelReader reads TestData.xlsx)
   → Page object methods → ActionDriver (waits, actions, logging)
   → Assertions
   │
   ▼
TestListener → Extent log + screenshot (UI)  |  API-style log (API)
   │            (RetryAnalyzer re-runs failures)
   ▼
@AfterMethod  → driver.quit(), ThreadLocal cleanup
   │
   ▼
TestListener.onFinish → ExtentManager.endTest() (flush report)
```

---

## 7. Getting Started

### Prerequisites
- JDK 21
- Maven
- Docker Desktop (for Selenium Grid)
- Chrome / Edge / Firefox (only when running locally)
- XAMPP with a local OrangeHRM instance (only for the DB tests)

### Run on Selenium Grid (default config)

```bash
git clone https://github.com/MohamedG-Dev/selenium-orange-framework.git
cd selenium-orange-framework

# Start the Grid
docker compose -f docker/docker-compose.yml up -d

# Run the suite
mvn clean test

# Stop the Grid
docker compose -f docker/docker-compose.yml down
```

Grid console: `http://localhost:4444`

### Run locally (no Grid)
Set `seleniumGrid=false` in `src/main/resources/config.properties`, then run:

```bash
mvn clean test
```

### Outputs
- **Extent report:** `src/test/resources/extentReport/ExtentReport.html`
- **Screenshots:** `src/test/resources/screenshots/`
- **Logs:** `logs/app.log` and `logs/error.log`
- **TestNG / Surefire reports:** `target/surefire-reports/`

---

## 8. Selenium Grid (Docker)

`docker/docker-compose.yml` starts Selenium Grid 4.54.0:

| Service | Image | Max sessions |
|---|---|---|
| `selenium-hub` | selenium/hub | n/a (ports 4442, 4443, 4444) |
| `chrome` | selenium/node-chrome | 1 |
| `firefox` | selenium/node-firefox | 4 |
| `edge` | selenium/node-edge | 2 |

Each node uses a 2 GB shared-memory allocation for browser stability. The `localhost` hostname is mapped to the host machine so containerised browsers can reach an application running locally.

---

## 9. CI/CD (Jenkins)

The `Jenkinsfile` runs these stages:

1. **Start Selenium Grid via Docker Compose**: brings up the Grid and waits for it to be ready
2. **Checkout**: pulls the `main` branch from GitHub
3. **Build**: `mvn clean install`
4. **Test**: `mvn test`
5. **Stop Selenium Grid**: tears the Grid down
6. **Reports**: publishes the Extent Spark report using the HTML Publisher plugin

**Post actions:** archive the Extent HTML report, publish JUnit results from `target/surefire-reports`, and send an HTML email on success or failure that includes the build URL and a link to the report.

---

## 10. Design Principles

1. **Separation of concerns**: tests, pages, actions, data, reporting and configuration are independent layers.
2. **Thread safety**: no shared static driver; `ThreadLocal` for driver, action driver and soft assertions.
3. **Single point of interaction**: all Selenium calls go through `ActionDriver`.
4. **Configuration over code**: browser, headless mode, Grid and waits are changed in `config.properties`, not in code.
5. **Data separated from logic**: test data lives in Excel.
6. **Observability**: every run produces logs, screenshots and an HTML report.
7. **Resilience**: retry analyzer and explicit waits reduce flakiness.

---

## 11. Possible Enhancements

- Environment-specific config (QA / UAT / PROD)
- Secrets management for credentials (Jenkins credentials store, environment variables)
- Allure reporting alongside Extent
- Parallel methods and larger Grid capacity
- Docker image for the test runner itself

---

## Author

**Mohamed**
GitHub: [MohamedG-Dev](https://github.com/MohamedG-Dev)
