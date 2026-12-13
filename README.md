# To-Do List (CLI)

A simple command-line to-do app in Python. Add tasks, organize them with tags and priorities, and keep track of what's done. Tasks are saved automatically.

## Features
- Add tasks with a **description, due date, priority and tags**
- Filter tasks by **priority, due date, tag or keyword**
- Mark tasks as **completed**
- Delete tasks
- **Color-coded priorities** in the terminal
- Saves to `tasks.json` after every change and loads it on startup
- Clear error messages for bad input, using custom exceptions:
  - `InvalidDateError`
  - `InvalidPriorityError`
  - `TaskNotFoundError`

## Example task
| Field | Example |
|---|---|
| Description | Submit project report |
| Due date | 2025-07-01 (format: YYYY-MM-DD) |
| Priority | Low / Medium / High |
| Tags | work, urgent |

## Run it
```bash
pip install colorama
python main.py
```
Then choose an option from the menu.
