# Pixelssuite TestNG Project

This project runs the `PixelssuiteTest` automation suite using TestNG + Selenium + WebDriverManager.

## Project structure

- `pom.xml` - Maven dependencies and TestNG execution setup
- `testng.xml` - TestNG suite file
- `src/test/java/tests/PixelssuiteTest.java` - your test class with 50 test cases
- `src/test/resources/files/` - files used by upload test cases

## Prerequisites

- Java 17+ installed
- Maven 3.8+ installed
- Google Chrome installed
- Internet access to open `https://www.pixelssuite.com/`

## Run all tests

```bash
mvn test
```

## Run one specific test method

```bash
mvn -Dtest=tests.PixelssuiteTest#TC001_homepage test
```

## Generate HTML report

After test execution, generate a Maven HTML report:

```bash
mvn surefire-report:report
```

Report output path:

- `target/site/surefire-report.html`

TestNG default outputs (also useful):

- `test-output/emailable-report.html`
- `test-output/index.html`

## Notes

- Replace placeholder files in `src/test/resources/files/` with real files if your app validates file format/content.
- If Maven dependency download fails, ensure enough free disk space is available for local `.m2` cache.
