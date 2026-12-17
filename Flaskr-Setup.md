# 1. Clone `pallets/flask`
```bash
git clone https://github.com/pallets/flask.git
```

# 2. Setup `venv`
**Run these commands on the repository root path.**
```bash
cd flask
mkdir .venv
python3 -m venv .venv
.venv/bin/pip install -e .
```

# 3. Custom Blog Title
```html
<!-- $FLASK_ROOT/examples/tutorial/flaskr/templates/base.html -->

<!-- Change this -->
<title>{% block title %}{% endblock %} - Flaskr Blog</title>

<!-- To this -->
<title>{% block title %}{% endblock %} - CUSTOM PAGE TITLE</title>

<!-- Change this -->
<h1><a href="{{ url_for('index') }}">Flaskr Blog</a></h1>

<!-- To this -->
<h1><a href="{{ url_for('index') }}">CUSTOM HEADER TITLE</a></h1>

```

# 4. Test Customization
```bash
$FLASK_ROOT/.venv/bin/python3 -m flask --app examples/tutorial/flaskr init-db
$FLASK_ROOT/.venv/bin/python3 -m flask --app examples/tutorial/flaskr run
```

**If it works, you should see this.**
```
 * Running on http://127.0.0.1:5000
```