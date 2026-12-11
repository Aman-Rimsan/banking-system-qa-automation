# Banking System – Software Quality Assurance & Test Automation

## Project Overview

A Python-based banking management system developed to demonstrate software quality assurance, automated testing, functional validation, and transaction processing.

The project implements a command-line banking application with separate frontend and backend components, supported by automated regression testing, backend unit testing, and daily and weekly batch-processing scripts.

The primary objective is to ensure software reliability, transaction accuracy, and consistent system behavior through structured testing methodologies.

## Project Highlights

- 32 frontend test scenarios
- 11 successfully passing backend unit tests
- Automated terminal output validation
- Automated transaction file validation
- Daily and weekly banking simulations
- Standard and administrative user sessions
- Modular frontend and backend architecture
- Documented test cases, design specifications, and failure reports

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Application development |
| Python unittest | Automated backend unit testing |
| Bash | Test automation and batch processing |
| Git | Version control |
| GitHub | Collaborative development |
| Linux/Unix Commands | File comparison and script execution |

## System Architecture

The application is divided into three primary components.

### Frontend

The frontend provides a command-line interface for banking operations, handles user input, validates transaction requests, and generates transaction files.

Responsibilities include:

- User session management
- Standard and administrative access
- Banking operations
- Input validation
- Transaction recording
- Error handling

### Backend

The backend processes recorded transactions, updates account balances, enforces business constraints, and generates updated account files.

Responsibilities include:

- Transaction file parsing
- Transaction processing
- Account management
- Banking constraint validation
- Transaction fee processing
- Error logging
- Master account file generation
- Current account file generation

### Test Automation

Automated test scripts execute predefined input scenarios and compare actual system outputs against expected results.

The testing framework validates both terminal responses and generated transaction files.

## Banking Operations

| Operation | Description |
|---|---|
| Login | Start a standard or administrative session |
| Logout | End a session and generate transaction records |
| Withdrawal | Withdraw funds from an account |
| Deposit | Deposit funds into an account |
| Transfer | Transfer funds between accounts |
| Pay Bill | Process payments to supported payees |
| Create Account | Create a new bank account |
| Delete Account | Remove an existing account |
| Disable Account | Disable an existing account |
| Change Plan | Modify an account's banking plan |

Administrative operations are restricted according to the application's session rules.

## Software Quality Assurance

The project applies multiple software testing techniques to evaluate functionality, reliability, and correctness.

### 1. Functional Testing

Functional test scenarios evaluate whether the banking system behaves according to its specified requirements.

Test scenarios include:

- Successful banking transactions
- Invalid account numbers
- Invalid account names
- Invalid payment amounts
- Transaction limit violations
- Negative transaction amounts
- Administrative privileges
- Account status restrictions
- Invalid user inputs

### 2. Automated Regression Testing

The frontend regression suite contains 32 predefined test scenarios.

Each test scenario includes input data and expected output files.

Two Bash scripts automate the validation process:

| Script | Purpose |
|---|---|
| `terminal_tests.sh` | Compares actual terminal output with expected terminal output |
| `transaction_tests.sh` | Compares generated transaction files with expected transaction files |

The scripts use the Unix `diff` command to identify discrepancies and report individual test outcomes as PASS or FAIL.

The 32 scenarios support 64 output comparisons across the two validation scripts.

### 3. Backend Unit Testing

The backend uses Python's built-in `unittest` framework to validate individual components independently.

#### Account Manager Tests

- Empty transaction lists
- End-of-session transactions
- Invalid transaction codes
- Valid transactions
- Two-transaction processing
- Multiple-transaction processing

#### Transaction Reader Tests

- Valid transaction files
- Empty files
- Missing transaction fields
- Missing file exception handling
- Incomplete transaction records

### Unit Test Results

| Test Suite | Tests | Passed | Failed |
|---|---:|---:|---:|
| Account Manager | 6 | 6 | 0 |
| Backend Transaction Reader | 5 | 5 | 0 |
| **Total** | **11** | **11** | **0** |

All 11 backend unit tests passed during verification.

### 4. Robustness Testing

Robustness testing evaluates the system's response to unexpected or invalid conditions, including:

- Malformed transaction records
- Invalid user input
- Missing files
- Invalid transaction codes
- Disabled accounts
- Negative transaction amounts
- Empty transaction files

These tests help identify potential software failures and evaluate the application's error-handling mechanisms.

### 5. System Integration and Batch Processing

The project includes automated daily and weekly banking simulations to exercise interactions between the frontend and backend.

## Daily and Weekly Batch Processing

### Daily Processing

The `daily.sh` script is designed to simulate a complete banking day by:

1. Executing two independent frontend banking sessions.
2. Generating individual transaction files.
3. Merging transaction records.
4. Executing backend transaction processing.
5. Generating updated master and current account files.
6. Preparing updated account information for the following day.

### Weekly Processing

The `weekly.sh` script executes the daily processing workflow across seven consecutive days.

The simulation includes:

- 7 banking days
- 2 sessions per day
- 14 banking sessions
- Daily transaction aggregation
- Persistent account updates between days

This workflow is designed to evaluate system integration and account consistency across multiple banking sessions.

## Repository Structure

    banking-system-qa-automation/
    |
    |-- front-end/
    |   |-- design/
    |   |-- source-code/
    |       |-- bank_system.py
    |       |-- bank_operations.py
    |       |-- transaction_recorder.py
    |       |-- accounts.txt
    |
    |-- back-end/
    |   |-- design/
    |   |-- back_end.py
    |   |-- account_manager.py
    |   |-- read.py
    |   |-- write.py
    |   |-- print_error.py
    |   |-- test_account_manager.py
    |   |-- test_backend.py
    |
    |-- frontend-tests/
    |   |-- accounts/
    |   |-- input/
    |   |-- expected-output/
    |   |-- actual-output/
    |
    |-- inputs/
    |-- terminal_tests.sh
    |-- transaction_tests.sh
    |-- daily.sh
    |-- weekly.sh
    |-- failure table.pdf
    |-- README.md

## Installation and Usage

### Prerequisites

- Python 3
- Bash
- Unix-compatible command-line environment

Clone the repository and navigate to its root directory.

### Run the Banking Application

    python front-end/source-code/bank_system.py front-end/source-code/accounts.txt transaction_output.txt

### Run Frontend Terminal Tests

    bash terminal_tests.sh

### Run Transaction File Tests

    bash transaction_tests.sh

### Run Backend Unit Tests

    cd back-end
    python -m unittest discover -v

### Run Daily Simulation

From the repository root:

    bash daily.sh 1

### Run Weekly Simulation

    chmod +x daily.sh weekly.sh
    bash weekly.sh

The batch-processing scripts currently use the Windows Python launcher (`py`). On Linux or other environments without this launcher, replace `py` with `python3` or the appropriate Python command.

Daily and weekly simulations modify account files. Use a backup of the original account data when repeating experiments.

## Project Documentation

The repository includes supporting documentation created throughout the software development and testing lifecycle.

Documentation includes:

- Frontend design document
- Backend design document
- Backend unit test cases
- Backend test report
- Software failure table
- Test input specifications
- Expected and actual test outputs

These documents support requirements validation, defect identification, test planning, and software maintenance.

## Technical Skills Demonstrated

- Software Quality Assurance (SQA)
- Software Testing Life Cycle (STLC)
- Software Development Life Cycle (SDLC)
- Automated testing
- Functional testing
- Regression testing
- Unit testing
- System integration
- Robustness testing
- Test case design
- Defect documentation
- Object-oriented programming
- Input validation and exception handling
- File processing
- Bash scripting
- Batch processing
- Modular software architecture
- Collaborative software development

## Future Improvements

- Integrate GitHub Actions for continuous automated testing.
- Introduce code coverage analysis.
- Generate automated test reports.
- Improve cross-platform compatibility.
- Implement a database-backed account management system.
- Expand automated integration testing.
- Improve test environment isolation.

## Contributors

- Amanulla Mohammed Rimsan
- Rishi Patel
- Abbas Akbar

## Acknowledgements

This project was developed as a collaborative academic project for a Software Quality Assurance course, demonstrating practical software development, automated testing, and quality assurance methodologies.
