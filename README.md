# Online Examination System

A Java console application that runs a full exam workflow — built as part of the Auspify Technologies Software Development Internship (Task 5, Advanced level).

## Features

- User authentication: Admin login and Student login, plus student self-registration
- Admin-managed multiple-choice question bank
- Auto-graded exam attempts for students
- Performance reports for taken exams
- File-based data persistence (`users.txt`, `questions.txt`, `results.txt`) — data survives between runs

## Tech Stack

- Java (core, no external dependencies)
- Plain-text file storage (pipe-delimited), no database server required

## How to Run

```bash
javac OnlineExaminationSystem.java
java OnlineExaminationSystem
```

Requires Java 8+.

Default admin credentials: `admin` / `admin123` (change in source if needed).

## Skills Demonstrated

- Authentication systems (role-based: admin/student)
- Data validation
- Auto-grading logic and reporting

## Note

The original task brief had the workflow descriptions for "Online Examination System" and "Task Management App" swapped between Task 5 and Task 6. This app was built to match its actual title — a full exam system — which best reflects the internship's intent.
