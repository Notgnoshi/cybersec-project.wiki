# Development Setup

Getting set up to work on CyberEd is easy; all you need is Python 3 and Pip, and then they can use the `Requirements.txt` file included in the repo to install the rest of your dependencies; for more information about setting this up, see the [Deployment](https://github.com/Notgnoshi/cybersec-project/wiki/Deployment) wiki page. We highly recommend setting up your system to use VirtualEnv, or some similar Python environment organizer.

# Project Structure

The CyberEd site follows a standard Django project structure, with a main
website folder (`/cybered`) and a number of 'app' folders `/landingpage`, `/hashing`...

For more general information about Django, see the [Django tutorial](https://docs.djangoproject.com/en/2.2/intro/overview/). It's worth noting that the CyberEd site uses a very stripped down version of Django features; it doesn't uses any of the Model or Database features, and session data is stored in JSON files handled by Django.

CybeEd is organized into Modules, which are logical blocks of information organized into a lesson, lecture, or lab-style sequence of pages. Modules generally cover a small topic and include both informational pages and interactive tools for learning about the topic. The first three modules added to the site were created as three separate Django apps; this is not necessary, but it is encouraged to at least separate modules about vastly different topics into different apps.

There are two folders in the CyberEd project which are not learning modules; they are the `shared` folder and the `landingpage` app. The landing page app queries the Django server to find the rest of the learning modules and list them on the main page. The `shared` folder contains templates, css, and Python code that is used across multiple modules. The most important part of the `shared` folder is the `shared.src.cybered` Python module. This module contains a number of classes and mixins which can be used to build a module that will be auto-detected by the landing page.

# Tutorial: Building a CyberEd Module

Here, we'll get you started creating new CyberEd modules; for details about the shared CyberEd Python module and other included resources, see the [Code Reference](https://github.com/Notgnoshi/cybersec-project/wiki/Code-Reference)

Create a new application

```shell
./manage.py startapp example
cd example
rm tests.py admin.py models.py
```

Then edit the `apps.py` file to edit the module config class to inherit from the `cybered.LessonModule`.
E.g., edit

```python
from django.apps import AppConfig

class ExampleConfig(AppConfig):
    name = 'example'
```

to look like this

```python
from shared.src import cybered

class ExampleConfig(cybered.LessonModule, CyberEdAppConfig):
    name = 'example'
    module_name = 'An Example Application'
    module_base_link = 'example/'
    module_start_link = 'page1'
    module_description = '...'
```

or alternatively

```python
from shared.src import cybered

class ExampleModule(cybered.LessonModule):
    name = 'example'
    module_name = 'An Example Application'
    module_base_link = 'example/'
    module_start_link = 'page1'
    module_description = '...'

class ExampleConfig(ExampleModule, CyberEdAppConfig):
  pass
```

Then create a `urls.py` file and add the first page to the `urlpatterns` list.

```python
from django.urls import path
from .apps import ExampleConfig
from .views import ExampleBeginView

app_name = ExampleConfig.name
urlpatterns = [path(ExampleConfig.module_start_link, ExampleBeginView.as_view(), name="page1")]
```

Finally, create a view and the corresponding HTML template for the begin page. Pages should inherit
from `cybered.PageMixin`. The page mixin will populate the header text for each page of the module
with the display name for the module. It is easiest to inherit pages from both your module and from
the page mixin, as in the first example below, but you may also create a separate type to do this,
as in the second example. Note that if you do the first, you must make sure your page is not indirectly
inheriting `django.apps.AppConfig`

```python
from django.views.generic import TemplateView
from example.apps import ExampleModule
from shared.src import cybered

class ExampleBeginView(ExampleModule, cybered.PageMixin, ExampleTemplateView):
    """The main page for the hashing module."""
    template_name = "example/page1.html"

"""Inhriting from ExampleConfig like this will not work, because ExampleConfig
inherits django.apps.AppConfig"""
# from example.apps import ExampleConfig
# class ExampleBeginView(ExampleConfig, cybered.PageMixin, ExampleTemplateView):
```

```python
from django.views.generic import TemplateView
from example.apps import ExampleModule
from shared.src import cybered

class ExamplePage(cybered.PageMixin):
    module_name = "Alternative module name"

class ExampleBeginView(ExamplePage, ExampleTemplateView):
    """The main page for the hashing module."""
    template_name = "example/page1.html"
```

Then create a templates directory and the the HTML template for the module begin page.

```shell
mkdir -p templates/example
touch templates/example/page1.html
```

The extra directory with the same name as the application is used to prevent collisions between
template names between modules.

Add the following HTML code to the `page1.html` file. The shared head.html and footer.html files
will set up the handle the `<body>` and `</body>` tags, as well as the page header, and the outermost div.

```html
{% include "includes/head.html" %}
    <p>Hello World.</p>

    <div class="container mt-3">
        <a href="{% url 'landingpage:index' %}" class="btn btn-secondary">Prev</a>
        <a href="{% url 'example:page2' %}" class="btn btn-primary">Next</a>
    </div>
{% include "includes/footer.html" %}
```

Finally, edit `cybered/cybered/settings.py` so that the `INSTALLED_APPS` list contains `"example.apps.ExampleConfig"`.
This will install the application in the CyberEd project, and cause a link to the application's first
page to appear on the landing page.

## Advanced Techniques
### Including new CSS
You may want to modify the header or footer for some reason; it is not recommended to do this other than for including new CSS sheets, but the header and footer blocks can be included in pieces to allow full customizability.

1. If you're going to add custom CSS, there needs to be a `static` directory within your app. Add new CSS pages to your app in the folder `[app]/static/[app]/`. The folder stucture includes the app name twice just like the `templates` directory in order to avoid name collisions
2. Rather than just using `{% include "includes/head.html" %}` to open your html page, you need to be a bit more verbose.
```html
{% load static %}
{% include "includes/html_start.html" %}

<head>
    {% include "includes/head/content.html" %}

    <!-- Add links for your own css here -->
    <link href="link/to/online/stylesheet" rel="stylesheet">

    <link rel="stylesheet" type="text/css" href="{% static '[app]/[new_stylesheet].css' %}">
</head>

{% include "includes/page/page_start.html" %}

<!-- Rest of your page -->

{% include "includes/footer.html" %}
```

### Pagination
Having a set of numeric buttons on your page to allow the user to jump to other pages or see how long the module is will likely be a desirable feature in modules. The classes and functions in `paginator.py` exist to help a developer set this up.

#### Create a `PageManager`
The `PageManager` contains a list of page names, urls, and template files that should be displayed in order. 

```Python
from shared.src import cybered

class ExamplePageManager(cybered.PageManager):
    page_list = (
        ("begin", ExampleModule.module_start_link, "example/begin.html"),
        ("firstpage", "first-page", "example/page1.html"),
        ...
        ("lastpage", "last-page", "example/final_page.html"),
    )
```

Each element of the `page_list` should contain the name of the page that Django will use to resolve `reverse()` queries (with scoping, if `APP_NAME` is set), the url string that should be matched to link to the page, and the path to the template file.

#### Create Paginated Views
Create Django Views which include the `PaginatedMixin`. You should have the same number of View classes as you define pages in the `PageManager`

```Python
from shared.src import cybered

class ExampleFirstPageView(cybered.PaginatedMixin, TemplateView):
    """The main page for the example module."""

    """ Set these settings to change what page buttons are shown """
    allow_next_previous_buttons = True
    allow_num_buttons = True
    show_disabled_pages = True
```
Pagination can be used with other Django View types.

If you want to disable some of the buttons, you can call `super().get_context_data()` and pass a list of page indexes that should be disabled.

```Python
from shared.src import cybered

class ExampleFirstPageView(cybered.PaginatedMixin, TemplateView):
    def get_context_data(self, **kwargs):
        page_list = []
        current_page = kwargs["page_index"]

        # Add numbers to page_list

        context = super().get_context_data(disabled_pages = page_list, **kwargs)

        # Add other stuff to context

        return context
```

This can be used to prevent site visitors from jumping to pages they have not reached yet or pages that require session data that is not present.

#### Include the paginator in your template

Add the following line to include the paginator to your HTML template: 
```html
{% include "includes/paginator.html" %}
```

#### Create your URL conf
In `urls.py`, populate `urlpatterns` with a call to `cybered.get_paginated_urls` instead of by manually setting paths. You can add extra URLs to the list after the initial paginated URLs are added.

```Python
from example.apps import ExampleModule
from example.page_manager import ExamplePageManager

app_name = ExampleConfig.name
urlpatterns = cybered.get_paginated_urls(
    [
        ExampleFirstPageView,
        ExampleSecondPageView,
        ...
        ExampleLastPageView
    ],
    ExamplePageManager,
    app_name
)
```

If your Views list is not the same size as the `PageManager`'s list, this will raise an exception.