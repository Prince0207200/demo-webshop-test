# 🛍️ Demo Web Shop – End-to-End Testing Project

📅 **Duration**: July 2025 – August 2025  
👨‍💻 **Role**: QA Engineer  
🧪 **Testing**: Manual + Automation  
🧰 **Tools & Tech**: Java, Selenium WebDriver, TestNG, Maven, WebDriverManager, Appium, Postman, JIRA, Jenkins, MySQL

---

## 🔍 Overview

A comprehensive QA project to validate the functionality and reliability of the Demo Web Shop e-commerce platform through both manual and automated testing. Includes backend validation, bug tracking, and CI integration.

---

## 🛠️ Tech Stack

- **Languages**: Java (Core Java, OOP)
- **Frameworks**: Selenium WebDriver, TestNG, Maven
- **Design Pattern**: Page Object Model (POM)
- **Build Tool**: Maven (Surefire Plugin)
- **Automation Tools**: WebDriverManager, Appium (for mobile)
- **API Testing**: Postman
- **Bug Tracking**: JIRA
- **Database**: MySQL
- **CI/CD**: Jenkins

---

## ✅ Functional Coverage

- User Registration  
- Login (valid/invalid)  
- Product Search  
- Add to Cart  
- Checkout Flow  
- API response verification  
- Backend validation via SQL  

---

## 🔧 Manual Testing

- Created SRS (Software Requirements Specification)
- Wrote detailed test scenarios and cases
- Performed UI, functional, boundary & negative testing
- Logged bugs in JIRA with severity, steps, and screenshots
- Validated DB entries using SQL queries

---

## 🤖 Automation Testing

- Developed test scripts in Java using Selenium, TestNG, and Maven
- Followed Page Object Model for reusable components
- Handled browser setup via WebDriverManager
- Executed tests via testng.xml & Maven CLI
- Automated critical workflows: registration, login, search, cart, and checkout
- Integrated Postman for API testing and Jenkins for CI execution

---


## 📁 Folder Structure
src/
├── test/
│ ├── java/
│ │ ├── base/
│ │ ├── pages/
│ │ ├── tests/
│ └── resources/
├── testng.xml
└── pom.xml



---
## 🚀 Run Instructions

### Prerequisites
- JDK 11+
- Maven
- Chrome/Edge browser
- IntelliJ/Eclipse

### Run Tests
```bash
# From CLI
mvn clean test

# Or via TestNG
Right-click testng.xml → Run as TestNG Suite
```
ThankYou
