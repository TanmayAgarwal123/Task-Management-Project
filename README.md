# Task Management (To-Do App)

A browser-based task board built with plain JavaScript and Bootstrap 5. Tasks are shown as cards with an image, title, description and type, and are saved in the browser's `localStorage`, so they survive a page refresh without any server.

## Features

- Add a task from a modal form: image URL, title, type and description
- Task cards in a responsive grid (a default image is used when no URL is given)
- Open a task in a detail modal
- Edit a task in place and save the changes
- Delete a task
- Search tasks by title
- Mobile layout with a fixed "Add New" button at the bottom of the screen

## How it works

`scripts/index.js` keeps a single `state.taskList` array.

| Function | Role |
|---|---|
| `handleSubmit` | Reads the form, creates a task with a timestamp id, renders the card, saves |
| `htmlTaskContent` / `htmlModalContent` | Template functions that return the card and detail-modal HTML |
| `openTask` | Fills the detail modal for the clicked card |
| `editTask` / `saveEdit` | Make the card fields editable, then write the edits back to state |
| `deleteTask` | Removes the task from state and from the page |
| `searchTask` | Filters the rendered cards by title as you type |
| `updateLocalStorage` / `loadInitialData` | Persist state to `localStorage` and restore it on page load |

## Run it

```bash
git clone https://github.com/TanmayAgarwal123/Task-Management-Project.git
cd Task-Management-Project
open index.html
```

Bootstrap and Font Awesome load from CDNs, so the first load needs an internet connection.

## Structure

```
index.html         layout, add-task modal, detail modal
scripts/index.js   state, rendering and event handlers
styles/index.css   custom styles on top of Bootstrap
```

## Tech

HTML, CSS, JavaScript, Bootstrap 5.2, Font Awesome 6, `localStorage`.
