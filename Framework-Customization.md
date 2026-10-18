This wiki page explains about framework customization using `pallets/flask` as an example. Have in mind that different tools means different steps, even if the concept is the same.

The tools used in this tutorial are listed right below:
* Bash
* Python3 interpreter
* VSCode
* Firefox Web Browser

## Adding Custom Blog Title
First of all, `pallets/flask` has to be already installed in a VEnv to begin with the steps of this tutorial, i will leave a `pallets/flask` setting up tutorial on this [link](https://github.com/wakkokun/ed_projects_ace.git).


### Editing Blog
To add a custom title in the Flask blog home page, in this scenario is located in `<flask-cloned-dir>/examples/tutorial/flaskr/templates/base.html`, we will have to edit the mentioned file.

```html
<!-- Change this -->
<title>{% block title %}{% endblock %} - Flaskr Blog</title>

<!-- To this -->
<title>{% block title %}{% endblock %} - CUSTOM PAGE TITLE</title>

<!-- Change this -->
<h1><a href="{{ url_for('index') }}">Flaskr Blog</a></h1>

<!-- To this -->
<h1><a href="{{ url_for('index') }}">CUSTOM HEADER TITLE</a></h1>


```