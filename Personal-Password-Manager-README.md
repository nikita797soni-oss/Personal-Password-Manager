# Personal Password Manager \| Python

A command-line application developed using Python to generate random
passwords, save website credentials, and retrieve previously stored
password information.

## Project Overview

The Personal Password Manager is a Python-based application designed to
demonstrate basic password management through an interactive
command-line interface.

The application allows users to save website credentials, view
previously stored passwords, and generate random passwords using
Python's standard library.

It uses dictionaries to manage credential records and file handling
techniques to store and retrieve information across application
sessions. The password generator uses Python's `secrets` module to
select unpredictable characters.

## Features

### Save Passwords

-   Accept website names and passwords from users.
-   Store credentials in a Python dictionary.
-   Append newly entered credentials to a local text file.

### View Saved Passwords

-   Retrieve previously stored website credentials.
-   Display available website-password combinations.
-   Check whether stored records exist.

### Generate Random Passwords

-   Generate random 8-character passwords.
-   Include uppercase and lowercase letters.
-   Include numeric characters and special characters.
-   Use Python's `secrets` module for character selection.

### Persistent Data Storage

-   Store credentials in a local `passwords.txt` file.
-   Load previously saved records when the application starts.
-   Maintain records across application sessions.

### Interactive Menu

-   Navigate through the available application features.
-   Save, view, or generate passwords.
-   Exit the application when required.

## Technologies and Concepts

  Technology / Concept     Purpose
  ------------------------ ------------------------------------
  Python 3                 Core programming language
  `secrets` module         Random password generation
  `string` module          Access predefined character sets
  Dictionaries             Store website credentials
  File handling            Read and write password records
  Exception handling       Handle a missing password file
  Functions                Organize password generation logic
  Loops and conditionals   Control application flow

## Application Workflow

1.  Initialize an empty dictionary to store credentials.
2.  Check whether an existing password file is available.
3.  Load previously stored website credentials into the dictionary.
4.  Display the main application menu.
5.  Accept the user's selection.
6.  Save a website password, view stored credentials, or generate a
    password.
7.  Append newly entered credentials to the local text file.
8.  Continue until the user selects Exit.

## Project Structure

``` text
Personal-Password-Manager/
├── password_manager.py
├── .gitignore
├── README.md
└── screenshots/
    └── application_output.png
```

The `passwords.txt` file is created locally when credentials are saved.
It must be excluded from version control and should not be uploaded to
GitHub.

## Getting Started

### Prerequisites

-   Python 3.x
-   A Python-supported IDE or code editor (VS Code recommended).

No external Python packages are required.

### Installation and Execution

1.  Clone the repository:

    ``` bash
    git clone YOUR_GITHUB_REPOSITORY_URL
    ```

2.  Navigate to the project directory:

    ``` bash
    cd Personal-Password-Manager
    ```

3.  Run the application:

    ``` bash
    python password_manager.py
    ```

## Sample Output

### Main Menu

``` text
----- PERSONAL PASSWORD MANAGER -----

1. Save Password
2. View Password
3. Generate Password
4. Exit

Enter your Choice:
```

### Saving a Password

``` text
Enter your Choice: 1

Enter Website: example.com
Enter Password: ExamplePassword123

Saved!
```

### Generating a Password

``` text
Enter your Choice: 3

Generated Password: A7#kP9@m
```

*Illustrative output only. The actual generated password will vary.*

### Viewing Saved Passwords

``` text
Enter your Choice: 2

example.com : ExamplePassword123
```

## Security Considerations

This is an educational implementation, not a secure password vault.

The current version has important limitations:

-   Passwords are stored in plain text.
-   Master password authentication is not implemented.
-   Stored credentials are not encrypted.
-   Passwords are displayed without masking.

**Do not use this application to store real or sensitive credentials.**
A production-ready password manager would require a carefully designed
authentication and encryption system.

### Recommended `.gitignore`

Create a `.gitignore` file containing:

``` text
passwords.txt
__pycache__/
*.pyc
```

Make sure `passwords.txt` is not already tracked by Git before
publishing the repository.

## Key Learning Outcomes

-   Reading and writing files using Python.
-   Managing structured information using dictionaries.
-   Handling missing files with `try-except`.
-   Creating reusable functions.
-   Working with Python standard library modules.
-   Generating random passwords using the `secrets` module.
-   Building interactive command-line applications.
-   Recognizing basic security considerations in credential storage.

## Future Enhancements

-   Implement master password authentication.
-   Encrypt stored credentials using an established cryptographic
    library.
-   Add search functionality to retrieve passwords by website.
-   Implement password update and deletion features.
-   Allow users to generate passwords with customizable lengths.
-   Introduce password strength evaluation.
-   Mask passwords when displaying saved credentials.
-   Improve input validation and exception handling.
-   Develop a graphical user interface.

## Project Objective

This project was developed to gain practical experience with Python file
handling, dictionaries, functions, exception handling, and standard
library modules.

It demonstrates how Python fundamentals can be combined to develop an
interactive application with local data storage and password generation
capabilities
...
------------------------------------------------------------------------

**Author:** Nikita Soni\
**Domain:** Python Programming \| File Handling \| Application
Development
