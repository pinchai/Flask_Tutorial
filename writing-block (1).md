# Lesson: Flask CRUD with SQLite Database

## 1. Introduction to CRUD

CRUD represents the four fundamental operations used in database applications.

| Operation | SQL Command | Description |
|---|---|---|
| Create | INSERT | Add new records |
| Read | SELECT | Retrieve records |
| Update | UPDATE | Modify existing records |
| Delete | DELETE | Remove records |

### Example: Student Management System

We will develop an application with the following features:

1. Display all students.
2. Add a new student.
3. View student details.
4. Edit student information.
5. Delete a student.

## 2. Introduction to SQLite

SQLite is a lightweight relational database management system.

Features:

- No database server required.
- Stores data in a single database file.
- Supports SQL statements.
- Easy to integrate with Python.
- Suitable for small and medium-sized applications.

Python provides the built-in `sqlite3` module, so we do not need to install an additional database driver.

## 3. Project Setup

### Step 1: Create Project

```bash
mkdir flask_crud_sqlite
cd flask_crud_sqlite
```

### Step 2: Create Virtual Environment

macOS / Linux:

```bash
python3 -m venv venv
source venv/bin/activate
```

Windows:

```bash
python -m venv venv
venv\Scripts\activate
```

### Step 3: Install Flask

```bash
pip install flask
```

### Step 4: Create Project Structure

```text
flask_crud_sqlite/
│
├── app.py
├── database.py
├── students.db
│
├── templates/
│   ├── base.html
│   ├── students/
│   │   ├── index.html
│   │   ├── create.html
│   │   ├── edit.html
│   │   └── detail.html
│   │
│   └── components/
│       └── navbar.html
│
└── static/
    └── css/
        └── style.css
```

Note: `students.db` will be generated automatically when the database is initialized.

## 4. Create SQLite Database

We will create a database named `students.db` and a table named `students`.

### database.py

```python
import sqlite3

DATABASE = 'students.db'

def get_db_connection():
    conn = sqlite3.connect(DATABASE)
    conn.row_factory = sqlite3.Row
    return conn

def init_db():
    conn = get_db_connection()

    conn.execute("""
        CREATE TABLE IF NOT EXISTS students (
            id INTEGER PRIMARY KEY AUTOINCREMENT,
            name TEXT NOT NULL,
            email TEXT NOT NULL UNIQUE,
            gender TEXT,
            phone TEXT,
            created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
        )
    """)

    conn.commit()
    conn.close()
```

### Explanation

- `sqlite3.connect()`: Connect to SQLite database.
- `row_factory`: Allows accessing columns by name.
- `CREATE TABLE IF NOT EXISTS`: Creates the table if it does not exist.
- `PRIMARY KEY`: Defines the primary key.
- `AUTOINCREMENT`: Automatically generates IDs.
- `commit()`: Saves database changes.
- `close()`: Closes the database connection.

## 5. Configure Flask Application

### app.py

```python
from flask import Flask, render_template, request, redirect, url_for, flash
from database import get_db_connection, init_db

app = Flask(__name__)

app.secret_key = 'change-this-secret-key'

# Initialize database
init_db()


@app.route('/')
def home():
    return redirect(url_for('student_index'))


if __name__ == '__main__':
    app.run(debug=True)
```

### Explanation

| Function | Description |
|---|---|
| `Flask(__name__)` | Creates Flask application |
| `render_template()` | Renders HTML templates |
| `request` | Gets submitted form data |
| `redirect()` | Redirects to another route |
| `url_for()` | Generates route URLs |
| `flash()` | Displays notification messages |

## 6. READ: Display All Students

First, we will retrieve all student records from SQLite.

### app.py

```python
@app.route('/students')
def student_index():

    conn = get_db_connection()

    students = conn.execute("""
        SELECT * FROM students
        ORDER BY id DESC
    """).fetchall()

    conn.close()

    return render_template(
        'students/index.html',
        students=students
    )
```

### templates/students/index.html

```html
{% extends 'base.html' %}

{% block title %}Student List{% endblock %}

{% block content %}

<h2>Student Management</h2>

<a href="{{ url_for('student_create') }}">
    Add Student
</a>

<table border="1" cellpadding="10">

    <thead>
        <tr>
            <th>ID</th>
            <th>Name</th>
            <th>Email</th>
            <th>Gender</th>
            <th>Phone</th>
            <th>Action</th>
        </tr>
    </thead>

    <tbody>

        {% for student in students %}

        <tr>
            <td>{{ student.id }}</td>
            <td>{{ student.name }}</td>
            <td>{{ student.email }}</td>
            <td>{{ student.gender }}</td>
            <td>{{ student.phone }}</td>

            <td>
                <a href="{{ url_for(
                    'student_detail',
                    id=student.id
                ) }}">View</a>

                <a href="{{ url_for(
                    'student_edit',
                    id=student.id
                ) }}">Edit</a>

                <form method="POST"
                      action="{{ url_for(
                          'student_delete',
                          id=student.id
                      ) }}"
                      style="display:inline;">

                    <button type="submit"
                        onclick="return confirm('Delete this student?')">
                        Delete
                    </button>

                </form>
            </td>
        </tr>

        {% else %}

        <tr>
            <td colspan="6">No students found.</td>
        </tr>

        {% endfor %}

    </tbody>

</table>

{% endblock %}
```

### Explanation

- `fetchall()`: Retrieves all matching records.
- `for student in students`: Loops through records.
- `student.id`: Accesses a database column.
- `else`: Displays a message when the list is empty.

## 7. CREATE: Add New Student

We will create a form to insert student information into SQLite.

### app.py

```python
@app.route('/students/create', methods=['GET', 'POST'])
def student_create():

    if request.method == 'POST':

        name = request.form['name']
        email = request.form['email']
        gender = request.form['gender']
        phone = request.form['phone']

        conn = get_db_connection()

        try:
            conn.execute("""
                INSERT INTO students
                (name, email, gender, phone)
                VALUES (?, ?, ?, ?)
            """, (name, email, gender, phone))

            conn.commit()

            flash('Student created successfully!', 'success')

        except Exception as e:
            flash('Error: ' + str(e), 'danger')

        finally:
            conn.close()

        return redirect(url_for('student_index'))

    return render_template('students/create.html')
```

### templates/students/create.html

```html
{% extends 'base.html' %}

{% block title %}Add Student{% endblock %}

{% block content %}

<h2>Add New Student</h2>

<form method="POST">

    <div>
        <label>Name</label>
        <input type="text" name="name" required>
    </div>

    <div>
        <label>Email</label>
        <input type="email" name="email" required>
    </div>

    <div>
        <label>Gender</label>
        <select name="gender">
            <option value="Male">Male</option>
            <option value="Female">Female</option>
        </select>
    </div>

    <div>
        <label>Phone</label>
        <input type="text" name="phone">
    </div>

    <button type="submit">Save Student</button>

    <a href="{{ url_for('student_index') }}">Cancel</a>

</form>

{% endblock %}
```

### Important: request.form

Flask uses `request.form` to retrieve data submitted through an HTML form.

Example:

```python
name = request.form['name']
email = request.form['email']
```

### Important: SQL Parameters

Use `?` placeholders instead of directly concatenating user input into SQL statements.

```python
conn.execute(
    "INSERT INTO students (name, email) VALUES (?, ?)",
    (name, email)
)
```

This helps prevent SQL injection.

## 8. DETAIL: View Student Information

We will retrieve one student using the primary key.

### app.py

```python
@app.route('/students/<int:id>')
def student_detail(id):

    conn = get_db_connection()

    student = conn.execute("""
        SELECT * FROM students
        WHERE id = ?
    """, (id,)).fetchone()

    conn.close()

    if student is None:
        return "Student not found", 404

    return render_template(
        'students/detail.html',
        student=student
    )
```

### templates/students/detail.html

```html
{% extends 'base.html' %}

{% block title %}Student Details{% endblock %}

{% block content %}

<h2>Student Details</h2>

<p>ID: {{ student.id }}</p>
<p>Name: {{ student.name }}</p>
<p>Email: {{ student.email }}</p>
<p>Gender: {{ student.gender }}</p>
<p>Phone: {{ student.phone }}</p>
<p>Created At: {{ student.created_at }}</p>

<a href="{{ url_for('student_index') }}">
    Back to Students
</a>

{% endblock %}
```

### Explanation

`fetchone()` retrieves one matching record.

The `<int:id>` route parameter accepts an integer student ID.

## 9. UPDATE: Edit Student Information

We will retrieve the existing student and display its information inside an HTML form.

### app.py

```python
@app.route('/students/edit/<int:id>', methods=['GET', 'POST'])
def student_edit(id):

    conn = get_db_connection()

    student = conn.execute("""
        SELECT * FROM students
        WHERE id = ?
    """, (id,)).fetchone()

    if student is None:
        conn.close()
        return "Student not found", 404

    if request.method == 'POST':

        name = request.form['name']
        email = request.form['email']
        gender = request.form['gender']
        phone = request.form['phone']

        try:
            conn.execute("""
                UPDATE students
                SET name = ?,
                    email = ?,
                    gender = ?,
                    phone = ?
                WHERE id = ?
            """, (name, email, gender, phone, id))

            conn.commit()

            flash('Student updated successfully!', 'success')

        except Exception as e:
            flash('Error: ' + str(e), 'danger')

        finally:
            conn.close()

        return redirect(url_for('student_index'))

    conn.close()

    return render_template(
        'students/edit.html',
        student=student
    )
```

### templates/students/edit.html

```html
{% extends 'base.html' %}

{% block title %}Edit Student{% endblock %}

{% block content %}

<h2>Edit Student</h2>

<form method="POST">

    <div>
        <label>Name</label>
        <input
            type="text"
            name="name"
            value="{{ student.name }}"
            required
        >
    </div>

    <div>
        <label>Email</label>
        <input
            type="email"
            name="email"
            value="{{ student.email }}"
            required
        >
    </div>

    <div>
        <label>Gender</label>

        <select name="gender">

            <option value="Male"
                {% if student.gender == 'Male' %}selected{% endif %}>
                Male
            </option>

            <option value="Female"
                {% if student.gender == 'Female' %}selected{% endif %}>
                Female
            </option>

        </select>
    </div>

    <div>
        <label>Phone</label>
        <input
            type="text"
            name="phone"
            value="{{ student.phone or '' }}"
        >
    </div>

    <button type="submit">Update Student</button>

</form>

{% endblock %}
```

### Explanation

- `UPDATE`: Modifies existing database records.
- `WHERE id = ?`: Specifies which record to update.
- `value="{{ student.name }}"`: Displays existing values inside the form.
- `selected`: Selects the student's existing gender.

## 10. DELETE: Remove Student

We will delete a student using their ID.

### app.py

```python
@app.route('/students/delete/<int:id>', methods=['POST'])
def student_delete(id):

    conn = get_db_connection()

    conn.execute("""
        DELETE FROM students
        WHERE id = ?
    """, (id,))

    conn.commit()
    conn.close()

    flash('Student deleted successfully!', 'success')

    return redirect(url_for('student_index'))
```

### Explanation

- `DELETE FROM`: Removes records.
- `WHERE id = ?`: Identifies the record to delete.
- `commit()`: Saves the deletion.

**Important:** Always use a `WHERE` condition when deleting a specific record.

## 11. Template Inheritance

Create a reusable layout for all pages.

### templates/base.html

```html
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport"
          content="width=device-width, initial-scale=1.0">

    <title>{% block title %}Student Management{% endblock %}</title>

    <link rel="stylesheet"
          href="{{ url_for('static', filename='css/style.css') }}">
</head>

<body>

    {% include 'components/navbar.html' %}

    <main class="container">

        {% with messages = get_flashed_messages(with_categories=true) %}

            {% for category, message in messages %}

                <div class="alert {{ category }}">
                    {{ message }}
                </div>

            {% endfor %}

        {% endwith %}

        {% block content %}
        {% endblock %}

    </main>

</body>

</html>
```

### templates/components/navbar.html

```html
<nav>
    <h2>Student Management System</h2>

    <a href="{{ url_for('student_index') }}">
        Students
    </a>

    <a href="{{ url_for('student_create') }}">
        Add Student
    </a>
</nav>
```

## 12. Add CSS Styling

### static/css/style.css

```css
body {
    font-family: Arial, sans-serif;
    background: #f4f6f9;
    margin: 0;
}

nav {
    background: #212529;
    color: white;
    padding: 15px 30px;
}

nav a {
    color: white;
    margin-right: 15px;
    text-decoration: none;
}

.container {
    max-width: 1100px;
    margin: 30px auto;
    padding: 20px;
    background: white;
}

table {
    width: 100%;
    border-collapse: collapse;
    margin-top: 20px;
}

th, td {
    border: 1px solid #ddd;
    padding: 12px;
    text-align: left;
}

th {
    background: #343a40;
    color: white;
}

input, select {
    width: 100%;
    padding: 10px;
    margin: 8px 0 15px;
    box-sizing: border-box;
}

button {
    padding: 10px 15px;
    cursor: pointer;
}

.alert {
    padding: 12px;
    margin-bottom: 15px;
}

.success {
    background: #d4edda;
}

.danger {
    background: #f8d7da;
}
```

## 13. Run and Test Application

Start the application:

```bash
python app.py
```

Open the browser:

```text
http://127.0.0.1:5000
```

### CRUD Testing Checklist

| Test | Action | Expected Result |
|---|---|---|
| Create | Add a student | Student saved |
| Read | Open student list | Students displayed |
| Detail | Click View | Student details displayed |
| Update | Edit student | Student information updated |
| Delete | Delete student | Student removed |

## 14. Database Verification

You can verify records using the SQLite command-line interface.

Open database:

```bash
sqlite3 students.db
```

Display tables:

```sql
.tables
```

Display all students:

```sql
SELECT * FROM students;
```

Display one student:

```sql
SELECT * FROM students WHERE id = 1;
```

Update a student:

```sql
UPDATE students
SET name = 'Dara Updated'
WHERE id = 1;
```

Delete a student:

```sql
DELETE FROM students WHERE id = 1;
```

Exit SQLite:

```sql
.quit
```

## 15. Important SQL Commands

| SQL | Purpose |
|---|---|
| `CREATE TABLE` | Create a table |
| `INSERT INTO` | Insert records |
| `SELECT` | Retrieve records |
| `WHERE` | Filter records |
| `UPDATE` | Modify records |
| `DELETE` | Remove records |
| `ORDER BY` | Sort records |

## 16. Best Practices

1. Use parameterized SQL queries.
2. Close database connections after operations.
3. Validate form inputs on the server.
4. Handle database errors properly.
5. Use `POST` for data-changing operations.
6. Use `GET` for retrieving data.
7. Use `redirect()` after successful form submission.
8. Keep database operations separate from HTML templates.
9. Store secret keys in environment variables.
10. Use CSRF protection for production applications.
11. Avoid exposing raw database errors to end users.
12. Use a database migration strategy when the schema changes.

## 17. Lesson Summary

After completing this lesson, students should understand:

- SQLite database fundamentals.
- Connecting Flask to SQLite.
- Creating database tables.
- Retrieving records using SELECT.
- Inserting records using INSERT.
- Updating records using UPDATE.
- Deleting records using DELETE.
- Retrieving form data using request.form.
- Rendering database records using Jinja2.
- Handling flash messages.
- Implementing a complete CRUD application.

## 18. Student Practical Assignment

### Project: Student Management System

Build a complete Student Management System using Flask, SQLite, and Jinja2.

**Required Modules:**

1. Student Management
2. Course Management
3. Department Management

**Student Table:**

| Column | Data Type |
|---|---|
| id | INTEGER PRIMARY KEY |
| name | TEXT |
| email | TEXT UNIQUE |
| gender | TEXT |
| phone | TEXT |
| department_id | INTEGER |

**Course Table:**

| Column | Data Type |
|---|---|
| id | INTEGER PRIMARY KEY |
| course_name | TEXT |
| description | TEXT |

**Department Table:**

| Column | Data Type |
|---|---|
| id | INTEGER PRIMARY KEY |
| department_name | TEXT |

### Functional Requirements

- Create, Read, Update, and Delete students.
- Create, Read, Update, and Delete courses.
- Create, Read, Update, and Delete departments.
- Assign students to departments.
- Display department names instead of department IDs.
- Search students by name.
- Validate required fields.
- Display success and error messages.

### Advanced Challenges

1. Implement pagination.
2. Implement student search.
3. Add Bootstrap 5 styling.
4. Add student profile images.
5. Implement login and logout.
6. Add user roles (Admin and Staff).
7. Create a dashboard showing total students, courses, and departments.

**Submission Requirements:**

- Complete Flask source code.
- SQLite database file.
- Project screenshots.
- Database ERD.
- README.md installation guide.