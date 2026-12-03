# Lesson: Flask Jinja2 Template Engine

## 1. Introduction to Jinja2

Jinja2 is a template engine used by Flask to generate dynamic HTML pages.

It allows developers to combine HTML with dynamic data from Python.

**Why use Jinja2?**

- Display dynamic data from Python.
- Use variables inside HTML.
- Implement conditional statements.
- Loop through lists and database records.
- Reuse HTML layouts.
- Separate backend logic from frontend presentation.

Flask includes Jinja2 by default. No additional installation is required.

## 2. Project Structure

Create a Flask project with the following structure:

```text
flask_jinja/
│
├── app.py
│
├── templates/
│   ├── index.html
│   ├── about.html
│   ├── products.html
│   ├── base.html
│   └── contact.html
│
└── static/
    ├── css/
    │   └── style.css
    ├── js/
    └── images/
```

**Important:**
- `templates/` stores HTML template files.
- `static/` stores CSS, JavaScript, images, and other static files.
- `app.py` contains Flask application logic.

## 3. Render HTML Templates

Flask provides the `render_template()` function to render HTML files.

### app.py

```python
from flask import Flask, render_template

app = Flask(__name__)

@app.route('/')
def home():
    return render_template('index.html')

if __name__ == '__main__':
    app.run(debug=True)
```

### templates/index.html

```html
<!DOCTYPE html>
<html>
<head>
    <title>Flask Jinja2</title>
</head>
<body>
    <h1>Welcome to Flask Jinja2</h1>
    <p>This is my first template.</p>
</body>
</html>
```

Run the application:

```bash
python app.py
```

Open:

```text
http://127.0.0.1:5000
```

## 4. Display Variables

Jinja2 uses `{{ }}` to display variables.

### app.py

```python
@app.route('/profile')
def profile():
    return render_template(
        'profile.html',
        name='Dara',
        age=25,
        course='Python Flask'
    )
```

### templates/profile.html

```html
<h1>Student Profile</h1>

<p>Name: {{ name }}</p>
<p>Age: {{ age }}</p>
<p>Course: {{ course }}</p>
```

Output:

```text
Student Profile

Name: Dara
Age: 25
Course: Python Flask
```

## 5. Display Multiple Variables

You can pass a dictionary or multiple variables to a template.

### app.py

```python
@app.route('/student')
def student():
    student = {
        'id': 1,
        'name': 'Dara',
        'email': 'dara@example.com',
        'major': 'Information Technology'
    }

    return render_template(
        'student.html',
        student=student
    )
```

### templates/student.html

```html
<h1>Student Information</h1>

<p>ID: {{ student.id }}</p>
<p>Name: {{ student.name }}</p>
<p>Email: {{ student.email }}</p>
<p>Major: {{ student.major }}</p>
```

Jinja2 supports accessing dictionary values using dot notation or bracket notation.

```jinja2
{{ student.name }}
{{ student['name'] }}
```

## 6. Conditional Statements

Jinja2 supports `if`, `elif`, and `else`.

Syntax:

```jinja2
{% if condition %}
    ...
{% elif condition %}
    ...
{% else %}
    ...
{% endif %}
```

### app.py

```python
@app.route('/result')
def result():
    score = 85

    return render_template(
        'result.html',
        score=score
    )
```

### templates/result.html

```html
<h1>Student Result</h1>

<p>Score: {{ score }}</p>

{% if score >= 90 %}
    <h2>Grade A</h2>
{% elif score >= 80 %}
    <h2>Grade B</h2>
{% elif score >= 70 %}
    <h2>Grade C</h2>
{% else %}
    <h2>Failed</h2>
{% endif %}
```

## 7. Loop Statements

Use `for` to display multiple records.

### app.py

```python
@app.route('/products')
def products():

    products = [
        {'id': 1, 'name': 'Laptop', 'price': 800},
        {'id': 2, 'name': 'Mouse', 'price': 15},
        {'id': 3, 'name': 'Keyboard', 'price': 30}
    ]

    return render_template(
        'products.html',
        products=products
    )
```

### templates/products.html

```html
<h1>Product List</h1>

<table border="1">
    <tr>
        <th>ID</th>
        <th>Name</th>
        <th>Price</th>
    </tr>

    {% for product in products %}
    <tr>
        <td>{{ product.id }}</td>
        <td>{{ product.name }}</td>
        <td>${{ product.price }}</td>
    </tr>
    {% endfor %}
</table>
```

### Useful Loop Variables

| Variable | Description |
|---|---|
| `loop.index` | Current iteration starting at 1 |
| `loop.index0` | Current iteration starting at 0 |
| `loop.first` | True if first iteration |
| `loop.last` | True if last iteration |
| `loop.length` | Total number of items |

Example:

```jinja2
{% for product in products %}
    <p>{{ loop.index }}. {{ product.name }}</p>
{% endfor %}
```

## 8. Jinja2 Filters

Filters modify or format values.

Syntax:

```jinja2
{{ variable | filter_name }}
```

Common filters:

| Filter | Description | Example |
|---|---|---|
| `upper` | Uppercase | `{{ name|upper }}` |
| `lower` | Lowercase | `{{ name|lower }}` |
| `title` | Title case | `{{ name|title }}` |
| `capitalize` | Capitalize first character | `{{ name|capitalize }}` |
| `length` | Count items | `{{ products|length }}` |
| `default` | Default value | `{{ name|default('Guest') }}` |
| `round` | Round numbers | `{{ price|round(2) }}` |
| `join` | Join list values | `{{ names|join(', ') }}` |
| `safe` | Render trusted HTML | `{{ html|safe }}` |

Example:

```jinja2
<h2>{{ 'hello flask'|upper }}</h2>
<p>Total products: {{ products|length }}</p>
```

**Security Note:** Do not use the `safe` filter on untrusted user input because it can introduce cross-site scripting (XSS).

## 9. Template Inheritance

Template inheritance allows multiple pages to share one common layout.

Instead of repeating the HTML header, navigation, and footer on every page, create a base template.

### templates/base.html

```html
<!DOCTYPE html>
<html>
<head>
    <title>{% block title %}My Website{% endblock %}</title>
</head>
<body>

    <header>
        <h1>My Flask Website</h1>
    </header>

    <nav>
        <a href="/">Home</a>
        <a href="/about">About</a>
        <a href="/products">Products</a>
    </nav>

    <main>
        {% block content %}
        {% endblock %}
    </main>

    <footer>
        <p>Copyright 2026</p>
    </footer>

</body>
</html>
```

### templates/index.html

```jinja2
{% extends 'base.html' %}

{% block title %}
Home Page
{% endblock %}

{% block content %}
    <h2>Welcome to Home Page</h2>
    <p>This page extends base.html.</p>
{% endblock %}
```

### templates/about.html

```jinja2
{% extends 'base.html' %}

{% block title %}
About Us
{% endblock %}

{% block content %}
    <h2>About Us</h2>
    <p>Learn more about our company.</p>
{% endblock %}
```

**Important Jinja2 inheritance tags:**

- `{% extends %}`: Inherit a parent template.
- `{% block %}`: Define a section that child templates can override.
- `{% endblock %}`: End a block.

## 10. Include Template

The `include` statement allows you to reuse smaller HTML components.

Project structure:

```text
templates/
├── base.html
├── index.html
└── components/
    ├── navbar.html
    └── footer.html
```

### templates/components/navbar.html

```html
<nav>
    <a href="/">Home</a>
    <a href="/about">About</a>
    <a href="/products">Products</a>
</nav>
```

### templates/base.html

```jinja2
<!DOCTYPE html>
<html>
<head>
    <title>My Website</title>
</head>
<body>

    {% include 'components/navbar.html' %}

    {% block content %}
    {% endblock %}

    {% include 'components/footer.html' %}

</body>
</html>
```

## 11. Static Files (CSS and JavaScript)

Flask uses `url_for()` to generate URLs for static files.

### Project Structure

```text
static/
├── css/
│   └── style.css
└── js/
    └── app.js
```

### templates/base.html

```html
<head>
    <link
        rel="stylesheet"
        href="{{ url_for('static', filename='css/style.css') }}"
    >
</head>

<body>

    <h1>Flask Website</h1>

    <script src="{{ url_for('static', filename='js/app.js') }}"></script>
</body>
```

### static/css/style.css

```css
body {
    font-family: Arial;
    background: #f5f5f5;
}

h1 {
    color: blue;
}
```

## 12. URL Generation with url_for()

Use `url_for()` to generate URLs for Flask routes.

### app.py

```python
@app.route('/')
def home():
    return render_template('index.html')

@app.route('/about')
def about():
    return render_template('about.html')
```

### templates/index.html

```html
<a href="{{ url_for('home') }}">Home</a>

<a href="{{ url_for('about') }}">About</a>
```

For routes with parameters:

```python
@app.route('/user/<int:user_id>')
def user_detail(user_id):
    return render_template(
        'user.html',
        user_id=user_id
    )
```

Generate the URL:

```jinja2
<a href="{{ url_for('user_detail', user_id=10) }}">
    View User
</a>
```

## 13. Display Flash Messages

Flask flash messages are useful for showing success or error notifications.

### app.py

```python
from flask import Flask, render_template, flash, redirect, url_for

app = Flask(__name__)
app.secret_key = 'change-this-to-a-secure-secret'

@app.route('/success')
def success():
    flash('Data saved successfully!', 'success')
    return redirect(url_for('home'))
```

### templates/base.html

```jinja2
{% with messages = get_flashed_messages(with_categories=true) %}
    {% if messages %}
        {% for category, message in messages %}
            <div class="{{ category }}">
                {{ message }}
            </div>
        {% endfor %}
    {% endif %}
{% endwith %}
```

In a real application, use a secure secret key stored in an environment variable.

## 14. Jinja2 Syntax Summary

| Syntax | Purpose |
|---|---|
| `{{ variable }}` | Display a value |
| `{% if %}` | Conditional statement |
| `{% elif %}` | Additional condition |
| `{% else %}` | Alternative condition |
| `{% endif %}` | End condition |
| `{% for %}` | Loop |
| `{% endfor %}` | End loop |
| `{% extends %}` | Template inheritance |
| `{% block %}` | Define template block |
| `{% endblock %}` | End template block |
| `{% include %}` | Include another template |
| `{# comment #}` | Template comment |
| `{{ value|filter }}` | Apply a filter |

## 15. Best Practices

1. Keep Python business logic inside Flask routes, services, or other backend modules.
2. Keep HTML presentation inside Jinja2 templates.
3. Use template inheritance to avoid duplicate HTML.
4. Use includes for reusable components.
5. Use `url_for()` instead of hardcoding URLs.
6. Use filters for formatting values.
7. Avoid executing complicated business logic inside templates.
8. Never expose sensitive information in HTML.
9. Keep Jinja2 autoescaping enabled for HTML templates.
10. Never render untrusted HTML using the `safe` filter.

## 16. Lesson Summary

After completing this lesson, students should understand:

- What Jinja2 is.
- How to render HTML templates.
- How to pass Python variables into templates.
- How to use conditional statements.
- How to display lists using loops.
- How to use Jinja2 filters.
- How to implement template inheritance.
- How to reuse HTML components.
- How to load CSS and JavaScript.
- How to generate URLs using `url_for()`.
- How to display Flask flash messages.

## 17. Student Practice

Create a Flask application called **Student Management System**.

Requirements:

1. Create a Home page.
2. Create an About page.
3. Create a Student List page.
4. Create a Student Detail page.
5. Display student information using Jinja2 variables.
6. Use a loop to display multiple students.
7. Use conditions to display student status.
8. Use filters to format student names.
9. Create a `base.html` layout.
10. Use template inheritance for all pages.
11. Create reusable navbar and footer components.
12. Add CSS using the Flask static folder.

**Expected project structure:**

```text
student_management/
│
├── app.py
│
├── templates/
│   ├── base.html
│   ├── index.html
│   ├── about.html
│   ├── students.html
│   ├── student_detail.html
│   └── components/
│       ├── navbar.html
│       └── footer.html
│
└── static/
    └── css/
        └── style.css
```