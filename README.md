# To-Do List Web App

A clean, responsive to-do list built with HTML, CSS and vanilla JavaScript. Tasks are saved in the browser, so they are still there after a refresh.

## Project Overview

This is Task 5 of the Synent Technologies Web Development and Designing Internship. The goal was to build a working productivity tool without any framework, library or backend.

## Features

- Add tasks with the Add button or the Enter key
- Empty and space-only tasks are rejected
- Mark tasks as completed or pending
- Delete single tasks
- Total, pending and completed counts
- Filters: All, Active, Completed
- Clear all completed tasks, with a confirmation
- Messages for an empty list or an empty filter
- Tasks saved with LocalStorage
- Responsive layout and keyboard support

## Technologies Used

- HTML5
- CSS3 (Flexbox, Grid, custom properties, media queries)
- JavaScript (ES6+, no libraries)

## Folder Structure

```text
synent-task5-todoapp-fatima/
├── index.html
├── css/
│   └── style.css
├── js/
│   └── script.js
├── assets/
│   └── screenshots/
├── README.md
└── .gitignore
```

## Screenshots

_Screenshots will be added to `assets/screenshots/`._

| Desktop | Mobile |
| --- | --- |
| _Coming soon_ | _Coming soon_ |

## Run Locally

1. Clone the repository:
   `git clone https://github.com/YOUR-USERNAME/synent-task5-todoapp-fatima.git`
2. Open the folder in VS Code.
3. Install the **Live Server** extension.
4. Right-click `index.html` and choose **Open with Live Server**.

## How LocalStorage Works Here

- All tasks are kept in an array of objects: `{ id, text, completed }`.
- LocalStorage stores only text, so the array is saved with `JSON.stringify` under the key `synent-todo-tasks`.
- When the page opens, `JSON.parse` turns the text back into an array.
- Every add, complete or delete saves the array again.
- Missing or damaged data is ignored, so the app still opens.

The data stays in one browser on one device. Clearing the browser's site data removes it.

## Live Demo

_Link will be added after deployment._

## GitHub Repository

https://github.com/YOUR-USERNAME/synent-task5-todoapp-fatima

## Internship Information

- **Company:** Synent Technologies
- **Program:** Web Development and Designing Internship
- **Task:** Task 5 - To-Do App

## What I Learned

- Creating and updating page elements with DOM methods
- Handling many items with one listener (event delegation)
- Saving and loading data with LocalStorage and JSON
- Showing user input safely with `textContent`
- Building a responsive, keyboard-friendly layout
