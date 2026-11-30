# Expense Tracking System

A console-based C++ application for recording and reviewing personal expenses. Users can register, log in, add expenses, view entries, delete entries by description, and calculate total spending.

## Features

### Account flow
- Register with a username and password.
- Prevent duplicate usernames.
- Log in using registered credentials.
- Return to the main menu after logging out.

### Expense management
- Add an expense with a description and amount.
- View recorded expenses in a formatted table.
- Delete entries by description.
- Calculate total recorded expenses.

### Input and file handling
- Handle invalid menu choices and non-numeric input.
- Store account and expense data in user-specific text files.

## Requirements

- A C++ compiler such as GCC or MinGW.
- A terminal or command prompt.

## Build and run

The source file is named expense_tracking_system.cpp.

Linux / macOS:
```bash
g++ -std=c++11 expense_tracking_system.cpp -o ExpenseTracker
./ExpenseTracker
```

Windows (MinGW):
```powershell
g++ -std=c++11 expense_tracking_system.cpp -o ExpenseTracker.exe
.\ExpenseTracker.exe
```

## Data files

The program stores user credentials and expense entries in text files, using a separate file per username. These files are local application data, not a secure credential store.

**Security limitation:** storing passwords in plain text is not secure. Do not reuse a real password, use real personal or financial information, or treat this academic demonstration as suitable for production. A production version should use a well-reviewed password-hashing algorithm, access controls, and protected storage.

## Example expense output

```text
DESCRIPTION                     AMOUNT (PKR)
--------------------------------------------
Lunch at Cafe                    500.00
Grocery Shopping                1500.00
Uber Ride                        300.00
```

## Future improvements

- Replace plaintext password storage with password hashing.
- Add expense categories and monthly summaries.
- Export expense records to CSV.
- Add automated tests and stronger input validation.
- Consider a graphical interface.

## Academic project

This repository contains a first-semester programming project. Personal phone numbers previously listed in this README have been removed to avoid publishing personal contact details. For project questions, use the repository's GitHub Issues.
