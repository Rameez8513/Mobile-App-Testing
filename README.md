# Mobile App Testing — QA Automation Project

Automated and manual mobile testing suite for an Android app-downloader application, built using **Katalon Studio** integrated with **Appium (UiAutomator2)**. This project demonstrates hands-on, end-to-end mobile QA — covering manual testing, GUI-based automation, and script-level test writing — executed on a real physical Android device.

## Overview

This project reflects practical, hands-on experience gained in mobile QA automation, including working directly with a Flutter-based application's testing challenges (e.g. semantics/element visibility), real-device connection and debugging, and building a structured, reusable test suite.

## Approach — Three Testing Modes

- **Manual Testing** — exploratory verification of app flows before automating them, to define correct expected behavior
- **Recorder-Based Automation** — using Katalon's Mobile Recorder and Object Spy to capture UI elements and generate test steps directly from real device interactions
- **Script-Level Test Writing** — writing and refining Groovy test scripts directly for more precise control and reusable logic

## Tools & Technologies

- **Katalon Studio** — test automation IDE
- **Appium (UiAutomator2)** — underlying mobile automation engine
- **Android SDK / ADB** — real device communication and debugging
- **Physical Android Device** — all tests executed on a real local device (not emulator)
- **Git** — version control

## Test Cases

| ID | Name | Description | Priority |
|----|------|-------------|----------|
| TC_Login_001 | Verify Login with Google | Confirms the "Login with Google" flow initiates correctly and navigates as expected | High |
| TC_Search_001 | Verify Search button navigation | Confirms tapping the Search icon in the bottom navigation bar correctly routes to the Search screen | High |
| *(add more as you build them)* | | | |

## Test Suite

All test cases are grouped under a single Test Suite (`HomeScreen testing`) to allow single-run execution across multiple flows with consolidated pass/fail reporting.

## Project Structure

```
├── Scripts/              # Groovy test scripts (Login, Search, etc.)
├── Object Repository/    # Captured UI element locators
├── Test Suites/          # Grouped test case collections
├── Reports/              # Execution results (pass/fail, screenshots)
├── Include/              # Config files (e.g. log properties)
└── Profiles/             # Environment configurations
```

## How to Run

1. Open project in Katalon Studio
2. Connect an Android device via USB with debugging enabled
3. Open the desired Test Suite under `Test Suites/`
4. Click **Run** and select the connected device
5. View results under `Reports/`

## Key Learnings

- Real-device setup and debugging (ADB, USB debugging, device detection)
- Handling Flutter app testing challenges (element visibility/semantics)
- Building a reusable Object Repository for maintainable test scripts
- Structuring test suites for consolidated execution and reporting

## Author

Rameez — Final-year CS student, Flutter/Mobile App Developer, exploring SQA & mobile test automation.
