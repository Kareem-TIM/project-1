# Student Management System

A browser-based student management interface built with **HTML, Bootstrap, and JavaScript**. The frontend communicates with a separate FastAPI service to retrieve and manage student records.

## Preview

![Student Management System screenshot](./images/screenshot.png)

## Features

- Retrieve and display student records from the API.
- Add a student with name, age, and grade.
- View student details.
- Edit existing student records.
- Delete student records.
- Responsive table and form styling using Bootstrap.

## Tech Stack

- HTML5
- CSS3
- Bootstrap
- Vanilla JavaScript
- Fetch API
- FastAPI backend (separate repository)
  
## How It Works

The browser sends HTTP requests to the configured Students API. Student data is stored by the backend/database service, not in browser local storage.

```mermaid
flowchart LR
    U[User] --> UI[HTML / Bootstrap UI]
    UI --> JS[JavaScript Fetch API]
    JS --> API[FastAPI Students API]
    API --> DB[(MySQL Database)]
```

## Run Locally

1. Clone the repository:
   ```bash
   git clone https://github.com/Abdalrahman7401/student-mangement-system.git
   ```
2. Open `index.html` in a browser, or serve the folder with a local static web server.
3. Make sure the API endpoint configured in `js/main.js` is available and allows requests from your frontend origin.

## API Dependency

The frontend currently calls:

```text
https://studens-api-pyfastapi-beige.vercel.app/students
```

The API source code is maintained separately in [studens-api-pyfastapi](https://github.com/Abdalrahman7401/studens-api-pyfastapi).

## Notes

- This repository contains the frontend only; the API and database are separate.
- The API URL is currently configured directly in `js/main.js`.
- Before using real or sensitive student information, add proper authentication, authorization, and server-side validation.

## Possible Improvements

- Move the API base URL into a small configuration file.
- Improve loading, empty, and error states.
- Add client-side validation and safer DOM rendering.
- Add automated tests for the main user flows.
