[TASKTIFY Technical Documentation.md](https://github.com/user-attachments/files/36294459/TASKTIFY.Technical.Documentation.md)
# CS 26 Laboratory Examination – Technical Documentation

**Student:** Jamelah S. Tocalo

**Program:** TASKTIFY – Task Management System


---

## A. Program Title and Overview

**Program name:** TASKTIFY (Task Management System)

**Intended users:** Students and individuals who need to organize tasks, deadlines, and priorities, with a separate account for each user.

**Main purpose:** The program lets a user register and log in, then add, edit, delete, search, and filter tasks. It calculates whether each task is Upcoming, Due Soon, Overdue, or Completed, and shows statistics on a dashboard. It also includes a small "egg" feature that shows a random Bible verse.

The program is a desktop application built with Python and PyQt6 (`python main.py`). Data is saved in an SQLite database file, `tasktify.db`.

---

## B. Problem Description

People who track tasks on paper or in scattered notes forget deadlines and lose track of what is overdue. TASKTIFY keeps tasks in one place, separates them per user, and works out the due state automatically.

### Inputs

- Registration and login: username and password
- Task details: title, description, category, priority, due date, status
- Search text and filter choices (category, priority, status)
- Button clicks (Add, Edit, Delete, Sign Out, egg)

### Processing

- Hash the password with SHA-256 and compare it at login
- Validate task data (empty title, valid category, priority, status, and date)
- Compute days remaining to decide the due state
- Count tasks to produce dashboard statistics
- Filter tasks by search text, category, priority, and status

### Outputs

- Dashboard with five statistic cards and an Upcoming Tasks table
- My Tasks table with color-coded priority, status, and due state
- Message boxes for errors, confirmations, and success messages
- A random Bible verse dialog

---

## C. Program Objectives

| # | Objective | Status |
| --- | --- | --- |
| 1 | Allow users to register and log in securely with hashed passwords. | Done |
| 2 | Allow users to add, view, edit, and delete their own tasks. | Done |
| 3 | Validate all task input and show clear error messages. | Done |
| 4 | Calculate due states and dashboard statistics automatically. | Done |
| 5 | Provide search and filters to find tasks quickly. | Done |
| 6 | Store data permanently so it persists between runs. | Done |

---

## D. Program Requirements and Features

### Implemented features

- Login and registration with a loop that returns to the login window after sign out
- Separate task lists per user (every query uses `user_id`)
- Add, edit, and delete tasks with a confirmation before deleting
- Search by title, description, or category
- Filters for category, priority, and status, plus a Clear button
- Color-coded badges for priority, status, and due state
- Dashboard: Total, Pending, Completed, Overdue, Due Soon, and an Upcoming Tasks table
- Easter egg with animation and a random verse
- Data saved in `tasktify.db`

### Assumptions and limitations

- Usernames are unique and passwords are only trimmed and hashed with SHA-256 (no salt).
- Task categories and priorities are fixed lists.
- A due date in the past can still be saved; the task is then shown as Overdue.
- The Upcoming Tasks table on the dashboard lists every task that is not completed.
- There is no export or import of tasks to a text or CSV file yet (see Section K).

---

## E. Program Structure and Modules

```
TASKTIFY/
├── main.py              (starts the app and the login loop)
├── main_window.py       (main window: dashboard and tasks page)
├── styles.py            (stylesheets)
├── tasktify.db          (created automatically: SQLite database)
├── database/
│   └── database.py      (connection, table creation, query helpers)
└── features/
    ├── authentication/  (model, repository, service, view)
    ├── tasks/           (model, repository, service, view)
    └── easter_egg/      (model, repository, service, view)
```

| Layer | Purpose |
| --- | --- |
| `view.py` | What the user sees: dialogs, forms, buttons. |
| `service.py` | Business logic: validation, calculations, password hashing. |
| `repository.py` | Reads and writes the database using SQL. |
| `model.py` | Data classes (`User`, `Task`, `Verse`). |

**How the modules work together:** `main.py` creates a `Database`, passes it to `AuthRepository`, and passes that to `AuthService`. After a successful login, `MainWindow` creates a `TaskService` with a `TaskRepository`. A view calls a service, the service validates and decides, and the repository runs the SQL. Keeping each job in its own layer means a change to the database does not require changes to the screens.

```python
database = Database("tasktify.db")
auth_repo = AuthRepository(database)
auth_service = AuthService(auth_repo)
```

---

## F. Data Structures

### List

Lists hold collections of items. `TaskService.get_all_tasks()` returns a list of `Task` objects, and the filtering loop in `refresh_task_table` builds a new list called `filtered`. `VerseRepository.STATIC_VERSES` is a list of verses from which one is picked at random.

```python
filtered = []
for t in all_tasks:
    if match_search and match_cat and match_prio and match_stat:
        filtered.append(t)
```

### Tuple

Tuples hold fixed groups of values. SQL parameters are passed as tuples, and the login and register functions return tuples such as `(True, "Login successful!", user)`.

```python
row = self.db.fetch_one("SELECT ... WHERE username = ?", (username,))
```

### Dictionary

Dictionaries store named values. A user row is converted with `dict(row)`, the task form returns its data as a dictionary, and statistics are returned as a dictionary.

```python
return {
    "total": len(tasks),
    "pending": sum(t.status == "Pending" for t in tasks),
    "completed": sum(t.status == "Completed" for t in tasks),
}
```

### Data classes

`Task`, `User`, and `Verse` are `@dataclass` classes. They group related fields under names, and `Task.from_row()` builds a task from a database row.

---

## G. Functions

### `features/authentication/service.py`

| Function | Parameters | Returns | Purpose |
| --- | --- | --- | --- |
| `_hash_password` | `password` | string | Returns the SHA-256 hash of the password. |
| `register` | `username, password` | tuple `(success, message)` | Validates, checks for duplicates, and saves a new user. |
| `login` | `username, password` | tuple `(success, message, user)` | Checks the username and password hash. |

### `features/tasks/service.py`

| Function | Parameters | Returns | Purpose |
| --- | --- | --- | --- |
| `create_task` | `user_id, title, description, category, priority, due_date, status` | new task ID | Cleans and validates input, then saves a task. |
| `update_task` | `task_id, user_id, ...` | boolean | Validates and updates a task. |
| `delete_task` | `task_id, user_id` | boolean | Deletes a task of that user. |
| `get_all_tasks` | `user_id` | list of `Task` | Returns all tasks of a user. |
| `validate_task` | `title, category, priority, due_date, status` | nothing | Raises `ValueError` if any value is invalid. |
| `get_due_state` | `task` | string | Returns Completed, Overdue, Due Soon, or Upcoming. |
| `get_statistics` | `user_id` | dictionary | Counts total, pending, completed, overdue, and due soon. |

### Code excerpt 1: validating a task

```python
@staticmethod
def validate_task(title, category, priority, due_date, status):
    if not title:
        raise ValueError("Task title cannot be empty.")
    if category not in ["School", "Project", "Personal", "Other"]:
        raise ValueError("Please select a valid category.")
    ...
    try:
        datetime.strptime(due_date, "%Y-%m-%d")
    except ValueError:
        raise ValueError("Please enter a valid due date.")
```

The function checks each value and raises a `ValueError` with a clear message when something is wrong. The date is checked with `strptime`, so impossible dates such as `2026-02-31` are rejected.

### Code excerpt 2: deciding the due state

```python
days_remaining = (due_date - date.today()).days

if days_remaining < 0:
    return "Overdue"
if days_remaining <= 2:
    return "Due Soon"
return "Upcoming"
```

The number of days between the due date and today decides the state. Negative means overdue, two days or fewer means due soon, and anything later is upcoming. Completed tasks return early with the state "Completed".

### Code excerpt 3: user-specific queries

```python
def get_all(self, user_id):
    rows = self.db.fetch_all("""
        SELECT * FROM tasks
        WHERE user_id = ?
        ORDER BY due_date ASC, id DESC
    """, (user_id,))
    return [Task.from_row(row) for row in rows]
```

The `WHERE user_id = ?` condition makes sure each user only sees their own tasks. The `?` placeholder passes the value separately from the SQL text, which prevents SQL injection.

---

## H. File Handling and Data Storage

The program stores its data in a single SQLite file, `tasktify.db`, which `sqlite3.connect()` creates automatically if it does not exist.

| Item | Detail |
| --- | --- |
| Storage file | `tasktify.db` (SQLite) |
| Tables | `users` (id, username, password\_hash) and `tasks` (id, user\_id, title, description, category, priority, due\_date, status) |
| Created by | `Database.create_tables()` using `CREATE TABLE IF NOT EXISTS` |
| Saving | `execute_query()` runs the SQL and calls `commit()` |
| Closing | `Database.close()` closes the connection when the app exits |

**Absent file:** If `tasktify.db` is missing, SQLite creates a new empty database and the tables are created on the first run, so the program starts without errors.

**Persistence:** Tasks and accounts remain after the program is closed and are available the next time it is run.

**Limitation:** The program does not yet read or write plain text or CSV files. Adding an Export Tasks feature is listed as a planned improvement.

---

## I. Error Handling

### Expected errors (input validation)

These come from user input. `TaskService.validate_task` raises `ValueError`, and the main window catches it and shows a warning instead of crashing.

```python
try:
    data = dialog.get_data()
    self.task_service.create_task(user_id=self.current_user["id"], **data)
    self.refresh_all()
except ValueError as error:
    QMessageBox.warning(self, "Invalid Task", str(error))
except Exception as error:
    QMessageBox.critical(self, "Database Error", f"Could not add the task.\n\n{error}")
```

| Situation | Where handled |
| --- | --- |
| Empty username or password at registration | `AuthService.register` returns a failure message |
| Username already exists | `AuthService.register` |
| Unknown username or wrong password | `AuthService.login` returns a failure message |
| Empty title, invalid category, priority, status, or date | `validate_task` raises `ValueError` |
| Task no longer exists when editing | `open_edit_dialog` shows "Task Not Found" |
| Database failure when saving | `except Exception` shows a "Database Error" message |
| Column already exists when upgrading the table | `except sqlite3.OperationalError` in `create_tables` |

### Confirmations

Deleting a task and signing out both ask for confirmation first, so the user cannot do them by accident.

---

## J. Testing, Debugging, and Results

Run each test in the real app, then fill in **Actual Result** and **Status** with what truly happened. If a test fails, describe the cause and the fix, then retest.

### J.1 Authentication

| ID | Test Scenario | Precondition | Test Steps | Expected Result | Actual Result | Status |
| --- | --- | --- | --- | --- | --- | --- |
| AUTH\_001 | Register a new account | App is open on the Welcome to TASKTIFY window | (1) Enter a new username (2) Enter a password (3) Click "Register" | Message "Registration successful! You can now log in." appears and the fields are cleared |  | Pass / Fail |
| AUTH\_NEG\_001 | Register with empty username and password | Login window is open | (1) Leave both fields blank (2) Click "Register" | Warning "Username and password cannot be empty." |  | Pass / Fail |
| AUTH\_NEG\_002 | Register with an empty password | Login window is open | (1) Enter a username (2) Leave password blank (3) Click "Register" | Warning "Username and password cannot be empty." |  | Pass / Fail |
| AUTH\_NEG\_003 | Register with an existing username | Username already registered | (1) Enter the existing username (2) Enter any password (3) Click "Register" | Warning "Username already exists." |  | Pass / Fail |
| AUTH\_002 | Login with valid credentials | Account is registered | (1) Enter the username (2) Enter the correct password (3) Click "Login" | Main window (Dashboard) opens and shows the username in the sidebar |  | Pass / Fail |
| AUTH\_NEG\_004 | Login with a non-existent user | Login window is open | (1) Enter an unregistered username (2) Enter any password (3) Click "Login" | Warning "User does not exist." and the user stays on the login window |  | Pass / Fail |
| AUTH\_NEG\_005 | Login with a wrong password | Account is registered | (1) Enter a valid username (2) Enter a wrong password (3) Click "Login" | Warning "Invalid password." and the password field is cleared |  | Pass / Fail |
| AUTH\_NEG\_006 | Login with blank fields | Login window is open | (1) Leave both fields blank (2) Click "Login" | Warning "User does not exist." and no main window opens |  | Pass / Fail |
| AUTH\_003 | Password is hidden while typing | Login window is open | (1) Type in the password field | Characters are masked |  | Pass / Fail |
| AUTH\_004 | Close the login window | Login window is open | (1) Click the window close button | Application closes completely |  | Pass / Fail |

### J.2 Dashboard

| ID | Test Scenario | Precondition | Test Steps | Expected Result | Actual Result | Status |
| --- | --- | --- | --- | --- | --- | --- |
| DSH\_001 | View greeting | User is logged in | (1) Open the Dashboard | Greeting matches the time of day (morning, afternoon, or evening) |  | Pass / Fail |
| DSH\_002 | View statistics cards | User has tasks | (1) Open the Dashboard | Total, Pending, Completed, Overdue, and Due Soon show correct counts |  | Pass / Fail |
| DSH\_003 | Statistics for a new user | New account with no tasks | (1) Open the Dashboard | All cards show 0 and the Upcoming Tasks table is empty |  | Pass / Fail |
| DSH\_004 | Upcoming Tasks list | User has pending tasks | (1) Open the Dashboard | Only non-completed tasks are listed with title, category, due date, and state |  | Pass / Fail |
| DSH\_005 | Due state colors | Tasks with different due dates exist | (1) Check the State column | Overdue is red, Due Soon is orange, Upcoming is blue |  | Pass / Fail |
| DSH\_006 | "View All" button | User is on the Dashboard | (1) Click "View All" | The My Tasks page opens |  | Pass / Fail |

### J.3 Task Management

| ID | Test Scenario | Precondition | Test Steps | Expected Result | Actual Result | Status |
| --- | --- | --- | --- | --- | --- | --- |
| TSK\_001 | Add a new task | User is logged in | (1) Click "Add Task" (2) Fill in title, description, category, priority, due date, and status (3) Click "Add Task" | Task is saved and appears in My Tasks with correct details |  | Pass / Fail |
| TSK\_NEG\_001 | Add a task with an empty title | Add Task dialog is open | (1) Leave the title blank (2) Fill other fields (3) Click "Add Task" | Warning "Task title cannot be empty." and no task is added |  | Pass / Fail |
| TSK\_002 | Add a task without a description | Add Task dialog is open | (1) Enter only a title (2) Click "Add Task" | Task is saved (description is optional) |  | Pass / Fail |
| TSK\_003 | Cancel adding a task | Add Task dialog is open | (1) Enter a title (2) Click "Cancel" | Dialog closes and no task is created |  | Pass / Fail |
| TSK\_004 | Add task from the sidebar | User is logged in | (1) Click "Add Task" under Quick Links (2) Fill in the form and save | Task is added and the My Tasks page is shown |  | Pass / Fail |
| TSK\_005 | View task list | User has tasks | (1) Click "My Tasks" | All tasks show title, category, priority, due date, status, and due state |  | Pass / Fail |
| TSK\_006 | Edit a task | At least one task exists | (1) Click "Edit" (2) Change details (3) Click "Save Task" | Updated details appear in the task list |  | Pass / Fail |
| TSK\_NEG\_002 | Edit a task with an empty title | Edit dialog is open | (1) Clear the title (2) Click "Save Task" | Warning "Task title cannot be empty." and the task is unchanged |  | Pass / Fail |
| TSK\_007 | Mark a task as completed | A pending task exists | (1) Click "Edit" (2) Set Status to "Completed" (3) Click "Save Task" | Status and Due State show Completed (green) |  | Pass / Fail |
| TSK\_008 | Delete a task | At least one task exists | (1) Click "Delete" (2) Click "Yes" | Task is removed from the list |  | Pass / Fail |
| TSK\_009 | Cancel deleting a task | At least one task exists | (1) Click "Delete" (2) Click "No" | Task remains in the list |  | Pass / Fail |
| TSK\_010 | Priority colors | Tasks with Low, Medium, and High priority exist | (1) Open My Tasks | High is red, Medium is orange, Low is green |  | Pass / Fail |

### J.4 Search and Filters

| ID | Test Scenario | Precondition | Test Steps | Expected Result | Actual Result | Status |
| --- | --- | --- | --- | --- | --- | --- |
| SRCH\_001 | Search an existing task | Tasks exist | (1) Type a keyword from a title, description, or category | Only matching tasks are displayed |  | Pass / Fail |
| SRCH\_NEG\_001 | Search a non-existent task | Tasks exist | (1) Type a keyword that matches nothing | Table is blank, no crash |  | Pass / Fail |
| SRCH\_002 | Filter by category | Tasks of different categories exist | (1) Choose a category | Only tasks of that category are shown |  | Pass / Fail |
| SRCH\_003 | Filter by priority | Tasks of different priorities exist | (1) Choose a priority | Only tasks with that priority are shown |  | Pass / Fail |
| SRCH\_004 | Filter by status | Pending and completed tasks exist | (1) Choose Pending or Completed | Only tasks with that status are shown |  | Pass / Fail |
| SRCH\_005 | Combine filters | Tasks exist | (1) Type a keyword (2) Select a category and a priority | Only tasks matching all conditions are shown |  | Pass / Fail |
| SRCH\_NEG\_002 | Filter with no matching tasks | Tasks exist | (1) Select a combination no task matches | Table is blank, no crash |  | Pass / Fail |
| SRCH\_006 | Clear filters | Filters or search text are applied | (1) Click "Clear" | Search box empties, dropdowns reset to "All", all tasks are shown |  | Pass / Fail |

### J.5 Sign Out, User Data, and Easter Egg

| ID | Test Scenario | Precondition | Test Steps | Expected Result | Actual Result | Status |
| --- | --- | --- | --- | --- | --- | --- |
| USR\_001 | Sign out | User is logged in | (1) Click "Sign Out" (2) Click "Yes" | Main window closes and the login window appears |  | Pass / Fail |
| USR\_002 | Cancel sign out | User is logged in | (1) Click "Sign Out" (2) Click "No" | User stays logged in on the same page |  | Pass / Fail |
| USR\_003 | Tasks are private per user | Two accounts exist and User A has tasks | (1) Log in as User B | User B does not see User A's tasks |  | Pass / Fail |
| USR\_004 | Data persists after restart | User has saved tasks | (1) Close the app (2) Run it again (3) Log in | Previously saved tasks are still shown |  | Pass / Fail |
| EGG\_001 | Reveal a verse | User is on the Dashboard | (1) Click the egg | Egg shakes and cracks, then a dialog shows a random verse and reference |  | Pass / Fail |
| EGG\_002 | Close the verse dialog | Verse dialog is open | (1) Click "Amen" | Dialog closes and the egg returns to normal |  | Pass / Fail |
| EGG\_003 | Click the egg again | Verse dialog was closed | (1) Click the egg again | A new verse is displayed |  | Pass / Fail |

### Debugging observations

Add any real defects you find here, using this format: what happened, the cause in the code, the fix you made, and how you retested it.

Points worth checking while you test:

- **Blank login:** logging in with blank fields shows "User does not exist." This works, but a clearer message such as "Please enter your username and password" would be friendlier.
- **Upcoming Tasks table:** it lists every task that is not completed, including overdue ones, not only tasks in the future.
- **Password security:** passwords are hashed with SHA-256 but without a salt, so identical passwords produce identical hashes.

---

## K. Conclusion

**What the program achieves:** TASKTIFY provides a complete task manager with accounts, validation, automatic due-state calculation, search and filters, a dashboard, and permanent storage. It is divided into view, service, repository, and model layers, uses lists, tuples, dictionaries, and data classes, and handles expected errors without crashing.

**Limitations:** There is no text/CSV export or import, passwords are not salted, and tasks cannot be sorted by clicking column headers.

**Possible improvements:**

1. Add an Export Tasks feature (CSV or text file) and an Import that handles a missing or invalid file.
2. Use a salted password hash, and add clearer validation messages on the login window.

---

## L. References

- Python documentation: `sqlite3`, `hashlib`, `datetime`, and `dataclasses`, https://docs.python.org/3/
- Qt for Python (PyQt6) documentation, https://www.riverbankcomputing.com/static/Docs/PyQt6/
- AI assistance: \[Describe honestly how you used Claude or other tools, for example for explaining code, fixing styling, and writing test cases, and state that you reviewed and understand the code.\]
