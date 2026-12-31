# To-Do List Web App

A clean, responsive to-do list application built with HTML, CSS, and vanilla JavaScript. Tasks are saved in the browser using LocalStorage, so they remain available after refreshing the page.

## Project Overview

This is Task 5 of the Synent Technologies Web Development and Designing Internship. The goal was to build a functional productivity tool using core web technologies without any frameworks, libraries, or backend.

## Features

- Add tasks using the Add button or Enter key
- Reject empty and space-only tasks
- Mark tasks as completed or pending
- Delete individual tasks
- Display total, pending, and completed task counts
- Filter tasks by All, Active, and Completed
- Clear all completed tasks with confirmation
- Display messages when the task list or filtered list is empty
- Save tasks using LocalStorage
- Responsive layout and keyboard support

## Technologies Used

- HTML5
- CSS3 (Flexbox, Grid, custom properties, and media queries)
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
│       ├── desktop.jpeg
│       └── mobile.jpeg
├── README.md
└── .gitignore
```

## Screenshots

### Desktop Preview

![To-Do App Desktop Preview](assets/screenshots/desktop.jpeg)

### Mobile Preview

![To-Do App Mobile Preview](assets/screenshots/mobile.jpeg)

## Run Locally

1. Clone the repository:

   ```bash
   git clone https://github.com/fatimaaziz27/synent-task5-todoapp-fatima.git
   ```

2. Open the project folder in VS Code.
3. Install the **Live Server** extension.
4. Right-click `index.html` and select **Open with Live Server**.

## How LocalStorage Works

- Tasks are managed using an array of objects containing `id`, `text`, and `completed` properties.
- The array is converted into a JSON string using `JSON.stringify()`.
- The JSON string is saved in LocalStorage under the key `synent-todo-tasks`.
- When the page loads, `JSON.parse()` converts the saved data back into an array.
- Adding, completing, or deleting tasks updates the saved data.
- Missing or damaged saved data is handled so the application can still open.

**Note:** Tasks are stored locally in the browser on the current device. Clearing the browser's site data will remove them.

## Live Demo

[View the To-Do List Web App](https://fatimaaziz27.github.io/synent-task5-todoapp-fatima/)

## GitHub Repository

[View Source Code on GitHub](https://github.com/fatimaaziz27/synent-task5-todoapp-fatima)

## Internship Information

- **Company:** Synent Technologies
- **Program:** Web Development and Designing Internship
- **Task:** Task 5 – To-Do App

## What I Learned

- Creating and updating page elements using DOM methods
- Handling multiple items with event delegation
- Saving and loading data using LocalStorage and JSON
- Displaying user input safely using `textContent`
- Building a responsive and keyboard-friendly layout