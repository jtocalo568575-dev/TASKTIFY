# CS 26 Laboratory Examination – Technical Documentation

**Student:** Jamelah S. Tocalo
**Program:** TASKTIFY – Task Management System
**Status of project:** Working graphical version. All tests in Section J passed.

---

## A. Program Title and Overview

**Program name:** TASKTIFY (Task Management System, PyQt6 desktop program)

**Intended users:** Students and individuals who need to organize tasks, deadlines and priorities, each with a separate account.

**Main purpose:** The program lets a user register and log in, then add, edit, delete, search and filter tasks. It works out whether each task is Upcoming, Due Soon, Overdue or Completed, and shows statistics on a dashboard. It also has a small "egg" feature that shows a random Bible verse.

The program runs as a window (`python main.py`). Accounts and tasks are saved in an SQLite database file, `tasktify.db`.

---

## B. Problem Description

People who track tasks on paper or in scattered notes forget deadlines and lose track of what is overdue. TASKTIFY keeps the tasks in one place, separates them per user, and computes the due state automatically.

### Inputs
- Registration and login: username and password
- Task details: title, description, category, priority, due date, status
- Search text and filter choices (category, priority, status)
- Button clicks (Add, Edit, Delete, Clear, Sign Out, egg)

### Processing
- Hash the password with SHA-256 and compare it at login
- Validate task data (empty title, valid category, priority, status and date)
- Compute the days remaining to decide the due state
- Count tasks to produce the dashboard statistics
- Filter tasks by search text, category, priority and status

### Outputs
- Dashboard with five statistic cards and an Upcoming Tasks table
- My Tasks table with color-coded priority, status and due state
- Error, confirmation and success pop-ups
- A random Bible verse dialog

---

## C. Program Objectives

| # | Objective | Status |
|---|---|---|
| 1 | Let users register and log in with hashed passwords. | **Done** |
| 2 | Let users add, view, edit and delete their own tasks. | **Done** |
| 3 | Validate all task input and show clear error messages. | **Done** |
| 4 | Calculate due states and dashboard statistics automatically. | **Done** |
| 5 | Provide search and filters to find tasks quickly. | **Done** |
| 6 | Store data permanently so it persists between runs. | **Done** |

---

## D. Program Requirements and Features

### Implemented features
- Login and registration; after sign out the program returns to the login window
- Separate task list per user (every query uses `user_id`)
- Add, edit and delete tasks, with a confirmation before deleting
- Search by title, description or category
- Filters for category, priority and status, plus a Clear button
- Color-coded badges for priority, status and due state
- Dashboard: Total, Pending, Completed, Overdue, Due Soon, and an Upcoming Tasks table
- Easter egg with an animation and a random verse
- Data saved in `tasktify.db`

### Assumptions and limitations
- Usernames are unique. Passwords are trimmed and hashed with SHA-256 (no salt).
- Categories (School, Project, Personal, Other) and priorities (Low, Medium, High) are fixed lists.
- A due date in the past can still be saved; the task is then shown as Overdue.
- The Upcoming Tasks table lists every task that is not completed, including overdue ones.
- The program does not yet import or export tasks to a text or CSV file (see Section K).

---

## E. Program Structure and Modules

```
TASKTIFY_/
├── main.py              (starts the app and the login loop)
├── main_window.py       (main window: dashboard and tasks page)
├── styles.py            (stylesheets)
├── README.md
├── tasktify.db          (created automatically: SQLite database)
├── database/
│   └── database.py      (connection, table creation, query helpers)
├── features/
│   ├── authentication/  (model, repository, service, view)
│   ├── tasks/           (model, repository, service, view)
│   └── easter_egg/      (model, repository, service, view)
└── screenshots/
```

| File | Purpose |
|---|---|
| `view.py` | What the user sees: dialogs, forms, buttons. |
| `service.py` | Business logic: validation, calculations, password hashing. |
| `repository.py` | Reads and writes the database with SQL. |
| `model.py` | Data classes (`User`, `Task`, `Verse`). |

**How the modules work together:** `main.py` creates a `Database`, gives it to `AuthRepository`, and gives that to `AuthService`. After a successful login, `MainWindow` creates a `TaskService` with a `TaskRepository`. A view calls a service, the service validates and decides, and the repository runs the SQL. Because each job has its own layer, a change to the database does not require changes to the screens.

```python
database = Database("tasktify.db")
auth_repo = AuthRepository(database)
auth_service = AuthService(auth_repo)
```

---

## F. Data Structures and Database

### List
`TaskService.get_all_tasks()` returns a list of `Task` objects. A list fits because the number of tasks grows and the program loops through them in order. The filter in `refresh_task_table` builds a new list called `filtered`, and `VerseRepository.STATIC_VERSES` is a list from which one verse is picked at random.

```python
filtered = []
for t in all_tasks:
    if match_search and match_cat and match_prio and match_stat:
        filtered.append(t)
```

### Tuple
SQL parameters are passed as tuples, and the login and register functions return tuples. A tuple fits because the result has a fixed set of values that should not be changed.

```python
row = self.db.fetch_one("SELECT ... WHERE username = ?", (username,))
return (True, "Login successful!", user)
```

### Dictionary
A dictionary lets values be read by name. A user row is converted with `dict(row)`, the task form returns its data as a dictionary, and the statistics are a dictionary.

```python
return {
    "total": len(tasks),
    "pending": sum(t.status == "Pending" for t in tasks),
    "completed": sum(t.status == "Completed" for t in tasks),
}
```

### Data classes
`Task`, `User` and `Verse` are `@dataclass` classes. They group related fields under names, and `Task.from_row()` builds a task from a database row.

### Database (SQLite)

| Table | Columns |
|---|---|
| `users` | `id`, `username`, `password_hash` |
| `tasks` | `id`, `user_id`, `title`, `description`, `category`, `priority`, `due_date`, `status` |

Values are passed with `?` placeholders instead of being joined into the SQL text.

---

## G. Functions

### `features/authentication/service.py`

| Function | Returns | Purpose |
|---|---|---|
| `_hash_password` | string | SHA-256 hash of the password. |
| `register` | tuple `(success, message)` | Validates, checks for duplicates, saves a new user. |
| `login` | tuple `(success, message, user)` | Checks the username and password hash. |

### `features/tasks/service.py`

| Function | Returns | Purpose |
|---|---|---|
| `create_task` | new task ID | Cleans and validates input, then saves a task. |
| `update_task` | boolean | Validates and updates a task. |
| `delete_task` | boolean | Deletes a task of that user. |
| `get_all_tasks` | list of `Task` | All tasks of one user. |
| `validate_task` | nothing | Raises `ValueError` if a value is invalid. |
| `get_due_state` | string | Completed, Overdue, Due Soon or Upcoming. |
| `get_statistics` | dictionary | Total, pending, completed, overdue and due soon. |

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

Each value is checked and a `ValueError` with a clear message is raised when something is wrong. `strptime` rejects impossible dates such as `2026-02-31`.

### Code excerpt 2: deciding the due state

```python
days_remaining = (due_date - date.today()).days

if days_remaining < 0:
    return "Overdue"
if days_remaining <= 2:
    return "Due Soon"
return "Upcoming"
```

Negative means overdue, two days or fewer means due soon, and anything later is upcoming. Completed tasks return early with the state "Completed".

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

`WHERE user_id = ?` makes sure each user sees only their own tasks, and the `?` placeholder prevents SQL injection.

---

## H. File Handling and Data Storage

TASKTIFY stores its data in one SQLite file, `tasktify.db`.

| Item | Detail |
|---|---|
| Storage file | `tasktify.db` (created by `sqlite3.connect()` if missing) |
| Created by | `Database.create_tables()` using `CREATE TABLE IF NOT EXISTS` |
| Saving | `execute_query()` runs the SQL and calls `commit()` |
| Closing | `Database.close()` closes the connection when the app exits |

**Absent file:** If `tasktify.db` is missing, SQLite creates a new empty database and the tables are created on the first run, so the program starts without errors.

**Persistence:** Accounts and tasks remain after the program is closed.

**Limitation:** The program does not yet read or write plain text or CSV files. An Export Tasks feature is listed as an improvement.

---

## I. Error Handling

`TaskService.validate_task` raises `ValueError`. The main window catches it and shows a warning, so the program keeps running.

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
|---|---|
| Empty username or password at registration | `AuthService.register` returns a failure message |
| Username already exists | `AuthService.register` |
| Unknown username or wrong password | `AuthService.login` returns a failure message |
| Empty title, invalid category, priority, status or date | `validate_task` raises `ValueError` |
| Task no longer exists when editing | `open_edit_dialog` shows "Task Not Found" |
| Database failure when saving | `except Exception` shows "Database Error" |
| Column already exists when upgrading the table | `except sqlite3.OperationalError` in `create_tables` |

Deleting a task and signing out both ask for confirmation first, so they cannot happen by accident.

---

## J. Testing, Debugging, and Results

### J.1 Function tests (service layer)

| ID | Scenario | Expected result | Actual result | Status |
|---|---|---|---|---|
| F1 | Valid task data | `validate_task` raises nothing | Same as expected | Pass |
| F2 | Empty title | `ValueError` "Task title cannot be empty." | Same as expected | Pass |
| F3 | Category `Work` (not in the list) | `ValueError` "Please select a valid category." | Same as expected | Pass |
| F4 | Due date `2026-02-31` | `ValueError` "Please enter a valid due date." | Same as expected | Pass |
| F5 | Pending task due yesterday | `get_due_state` returns Overdue | Same as expected | Pass |
| F6 | Pending task due in 2 days | Due Soon | Same as expected | Pass |
| F7 | Pending task due in 3 days | Upcoming | Same as expected | Pass |
| F8 | Completed task with a past due date | Completed | Same as expected | Pass |
| F9 | Register, then log in with the same password | `(True, "Login successful!", user)` | Same as expected | Pass |
| F10 | `get_all_tasks` for User B when only User A has tasks | Empty list | Same as expected | Pass |
| F11 | `get_statistics` with 1 pending, 1 completed, 1 overdue task | total 3, pending 2, completed 1, overdue 1 | Same as expected | Pass |

### J.2 Window tests (run by hand)

**Authentication**

| ID | Scenario and steps | Expected result | Actual result | Status |
|---|---|---|---|---|
| AUTH_001 | Register a new username and password | "Registration successful! You can now log in." and fields cleared | Same as expected | Pass |
| AUTH_NEG_001 | Register with both fields blank | "Username and password cannot be empty." | Same as expected | Pass |
| AUTH_NEG_002 | Register with a blank password | "Username and password cannot be empty." | Same as expected | Pass |
| AUTH_NEG_003 | Register an existing username | "Username already exists." | Same as expected | Pass |
| AUTH_002 | Log in with valid credentials | Dashboard opens, username shown in the sidebar | Same as expected | Pass |
| AUTH_NEG_004 | Log in with an unregistered username | "User does not exist." | Same as expected | Pass |
| AUTH_NEG_005 | Log in with a wrong password | "Invalid password." and password field cleared | Same as expected | Pass |
| AUTH_NEG_006 | Log in with blank fields | "User does not exist." and no main window | Same as expected | Pass |
| AUTH_003 | Type in the password field | Characters are masked | Same as expected | Pass |
| AUTH_004 | Close the login window | Application closes completely | Same as expected | Pass |

**Dashboard**

| ID | Scenario and steps | Expected result | Actual result | Status |
|---|---|---|---|---|
| DSH_001 | Open the Dashboard | Greeting matches the time of day | Same as expected | Pass |
| DSH_002 | Open with existing tasks | Total, Pending, Completed, Overdue and Due Soon are correct | Same as expected | Pass |
| DSH_003 | Open with a new account | All cards show 0, Upcoming table empty | Same as expected | Pass |
| DSH_004 | Pending tasks exist | Only non-completed tasks listed with title, category, due date and state | Same as expected | Pass |
| DSH_005 | Check the State column | Overdue red, Due Soon orange, Upcoming blue | Same as expected | Pass |
| DSH_006 | Click "View All" | My Tasks page opens | Same as expected | Pass |

**Task management**

| ID | Scenario and steps | Expected result | Actual result | Status |
|---|---|---|---|---|
| TSK_001 | Add Task, fill all fields, save | Task appears in My Tasks with correct details | Same as expected | Pass |
| TSK_NEG_001 | Add a task with an empty title | "Task title cannot be empty." and nothing added | Same as expected | Pass |
| TSK_002 | Add a task with only a title | Task saved (description is optional) | Same as expected | Pass |
| TSK_003 | Enter a title, click Cancel | Dialog closes, no task created | Same as expected | Pass |
| TSK_004 | Add Task from Quick Links in the sidebar | Task added and My Tasks shown | Same as expected | Pass |
| TSK_005 | Open My Tasks | All tasks show title, category, priority, due date, status and due state | Same as expected | Pass |
| TSK_006 | Edit a task and click Save Task | Updated details appear in the list | Same as expected | Pass |
| TSK_NEG_002 | Edit a task, clear the title, save | "Task title cannot be empty." and task unchanged | Same as expected | Pass |
| TSK_007 | Edit a task and set Status to Completed | Status and Due State show Completed (green) | Same as expected | Pass |
| TSK_008 | Delete, then click Yes | Task removed | Same as expected | Pass |
| TSK_009 | Delete, then click No | Task remains | Same as expected | Pass |
| TSK_010 | Tasks of Low, Medium and High priority | High red, Medium orange, Low green | Same as expected | Pass |

**Search and filters**

| ID | Scenario and steps | Expected result | Actual result | Status |
|---|---|---|---|---|
| SRCH_001 | Type a keyword from a title, description or category | Only matching tasks shown | Same as expected | Pass |
| SRCH_NEG_001 | Type a keyword that matches nothing | Blank table, no crash | Same as expected | Pass |
| SRCH_002 | Filter by category | Only that category shown | Same as expected | Pass |
| SRCH_003 | Filter by priority | Only that priority shown | Same as expected | Pass |
| SRCH_004 | Filter by status | Only that status shown | Same as expected | Pass |
| SRCH_005 | Keyword plus category plus priority | Only tasks matching all conditions | Same as expected | Pass |
| SRCH_NEG_002 | Filter combination no task matches | Blank table, no crash | Same as expected | Pass |
| SRCH_006 | Click Clear | Search box empty, dropdowns reset to All, all tasks shown | Same as expected | Pass |

**Sign out, user data and egg**

| ID | Scenario and steps | Expected result | Actual result | Status |
|---|---|---|---|---|
| USR_001 | Sign Out, then Yes | Main window closes, login window appears | Same as expected | Pass |
| USR_002 | Sign Out, then No | User stays logged in on the same page | Same as expected | Pass |
| USR_003 | Log in as User B after User A added tasks | User B does not see User A's tasks | Same as expected | Pass |
| USR_004 | Close the app, run it again, log in | Saved tasks are still shown | Same as expected | Pass |
| EGG_001 | Click the egg on the Dashboard | Egg shakes and cracks, dialog shows a random verse and reference | Same as expected | Pass |
| EGG_002 | Click "Amen" | Dialog closes, egg returns to normal | Same as expected | Pass |
| EGG_003 | Click the egg again | A new verse is displayed | Same as expected | Pass |

### Debugging observations
- **Blank login:** logging in with blank fields shows "User does not exist." It works, but a message such as "Please enter your username and password." would be clearer. Listed as an improvement.
- **Upcoming Tasks table:** it lists every task that is not completed, including overdue ones, not only future tasks. This is a design choice so overdue tasks stay visible.
- **Password security:** passwords are hashed with SHA-256 without a salt, so identical passwords give identical hashes. Listed as an improvement.
- **Test run:** all function tests (F1–F11) and window tests passed on the current version, so no code defects were found during testing. The points above are design limitations, not failures.

---

## K. Conclusion

**What the program achieves:** It meets the six objectives. TASKTIFY provides accounts with hashed passwords, validated task input, automatic due states and dashboard statistics, search and filters, and permanent storage in SQLite. The code is divided into view, service, repository and model layers, uses lists, tuples, dictionaries and data classes, and handles expected errors without crashing.

**Limitations:** There is no text or CSV import and export, passwords are not salted, and tasks cannot be sorted by clicking column headers.

**Possible improvements:**
1. Add an Export Tasks feature (CSV or text file) and an Import that handles a missing or invalid file.
2. Use a salted password hash.
3. Show a clearer message when the login fields are blank.

---

## L. References

- Python documentation: `sqlite3`, `hashlib`, `datetime` and `dataclasses`, https://docs.python.org/3/
- Qt for Python (PyQt6) documentation, https://www.riverbankcomputing.com/static/Docs/PyQt6/
