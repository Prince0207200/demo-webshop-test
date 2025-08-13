🛍️ Demo Web Shop – End-to-End Testing Project
📅 Duration: July 2025 – August 2025
👨‍💻 Role: QA Engineer
🧪 Testing: Manual + Automation
🧰 Tools & Tech: Java, Selenium WebDriver, TestNG, Maven, WebDriverManager, Appium, Postman, JIRA, Jenkins, MySQL

🔍 Overview
Comprehensive QA project to validate Demo Web Shop e-commerce platform functionality and reliability through manual and automated testing, backend validation, bug tracking, and CI integration.

🛠️ Tech Stack

Languages: Java (Core Java, OOP)

Frameworks: Selenium WebDriver, TestNG, Maven

Design Pattern: Page Object Model (POM)

Build Tool: Maven (Surefire Plugin)

Automation Tools: WebDriverManager, Appium (mobile)

API Testing: Postman

Bug Tracking: JIRA

Database: MySQL

CI/CD: Jenkins

✅ Functional Coverage

User Registration

Login (valid/invalid)

Product Search

Add to Cart

Checkout Flow

API Response Verification

Backend Validation via SQL

🔧 Manual Testing

Created Software Requirements Specification (SRS)

Wrote detailed test scenarios and cases

Performed UI, functional, boundary, and negative testing

Logged bugs in JIRA with severity, steps, and screenshots

Validated database entries using SQL queries

🤖 Automation Testing

Developed test scripts in Java with Selenium, TestNG, and Maven

Followed Page Object Model for reusable components

Managed browser setup via WebDriverManager

Executed tests via testng.xml and Maven CLI

Automated critical workflows: registration, login, search, cart, checkout

Integrated Postman for API testing

🔄 CI/CD Integration – Jenkins Pipeline

Configured Jenkins pipeline to automate Selenium TestNG test execution

Pipeline stages:

Checkout (GitHub)

Build (Maven compile)

Test Execution (mvn clean test)

Report Generation (TestNG reports, email notifications)

Post-build actions (notifications, downstream jobs)

Integrated Jenkins with GitHub for CI on every commit

Scheduled nightly builds for continuous testing

Managed Jenkins agents with browser drivers

Enabled parallel test execution via TestNG to optimize build time

📁 Folder Structure

pgsql
Copy
Edit
src/
├── test/
│   ├── java/
│   │   ├── base/
│   │   ├── pages/
│   │   ├── tests/
│   └── resources/
├── testng.xml
└── pom.xml
🚀 Run Instructions

Prerequisites:

JDK 11+

Maven

Chrome/Edge browser

IntelliJ/Eclipse IDE

Run Tests:

bash
Copy
Edit
# From CLI
mvn clean test

# Or via TestNG
Right-click testng.xml → Run as TestNG Suite
Thank You!
