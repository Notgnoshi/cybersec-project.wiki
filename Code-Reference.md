# Python Modules
Located in `shared/src/cybered`. All of the functions/classes listed here can be included by including the module `shared.src.cybered`.

## `modulemixin.py`
### `class LessonModule`
`LessonModule` is an abstract base class that defines a number of properties that it's sub-classes must inherit. Your Django `AppConfig` should also inherit `LessonModule` if you want it to be auto-discovered by the landing page app.

#### `name : str - @abstractmethod, @property`
The name of the module should be a short, simple string identifier for the module. It is not used on-screen at any point, and is used to identify the module internally. This property is also used by the Django `AppConfig` class.

#### `module_name : str - @abstractmethod, @property`
A longer, somewhat descriptive name of the module to be displayed on the landing page.

#### `module_base_link : str - @abstractmethod, @property`
A 'URL namespace' to put all pages in this module. URLs for this module will automatically take the form `[cybered site]/[module_base_link]/*`, and this portion of the URL will be handled by the main site URL config.

#### `module_start_link : str - @abstractmethod, @property`
Link within the URL namespace to the first page of the module. The full URL to the entry page will be of the form
`[cybered site]/[module_base_link]/[module_start_link]`.

#### `module_description : str - @abstractmethod, @property`
A description of the module to put on the site landing page

#### `scope(str) : str - @classmethod`
A class method to automatically scope a URL name as Django will, using the name of the class. If `APP_NAME` is set to the module's `name` in a `urls.py` file, then Django will scope URL names as `[APP_NAME]:[url name]`. Pass a url name to this function to get that scoped name. See included modules for examples of how to use this.

## `pagemixin.py`
### `class PageMixin`
`PageMixin` is a Python mixin class to populate some of the information in the page context which is used by the standard CyberEd header and footer templates.

#### `module_name : str - @abstractmethod, @property`
A longer, descriptive name for the module, like the `module_name` property in `LessonModule`. It is not required to be the same value, using a similar name is recommended to avoid confusion. This value will be displayed on the top of the page in the standard CyberEd header block.

#### `get_context_data(self, **kwargs) : dict`
The 'mixin' portion of this class. This method populates the `module_name` context data for the Django rendering context. It assumes that `super().get_context_data(**kwargs)` can be called.

## `paginator.py`
### `class PaginatorError(TypeError)`
Base type for the following exceptions thrown by the pagination code.
### `class NoPagesFoundError(PaginatorError)`
### `class PageViewCountMismatchError(PaginatorError)`
### `class NonPaginatedViewError(PaginatorError)`
### `class PageManager`
Abstract base class which requires listing a set of pages to be paginated. Classes which inherit `PageManager` can be passed to the `get_paginated_urls` function to generate a Django URL conf which will populate pagination information.

#### `page_list : list of tuples - @abstract, @property`
Returns the urls, names, and templates of a set of pages in the order that they should be paginated. This information will be combined with a list of Django Views to generate a URL conf. Each element of the list returned here should be a `(str, str, str)` tuple where the strings represent a page name (for reference within Django), page url, and template file.

### `class PaginatedMixin`
Mixin for Django Views to populate the paginator information in the render context.

#### `allow_next_previous_buttons : bool - Default True`
Set False to remove the 'Next' and 'Previous' buttons from the paginator

#### `allow_num_buttons : bool - Default True`
Set False to remove the numeric buttons on the paginator

#### `show_disabled_pages : bool - Default True`
Set False to omit buttons on the paginator that are disabled for any reason

#### `get_context_data(self, disabled_pages=None, **kwargs) : dict`
The mixin portion of this class. Assumes `super().get_context_data(**kwargs)` can be called. Pass in a list of indexes to the `disabled_pages` keyword argument to make those buttons un-clickable in the paginator. Setting the current page + 1 disabled will also disable the 'Next' button, and similarly for the Previous button.

If the View was added to the URL conf using `get_paginated_urls`, then the `**kwargs` will contain the key `page_index` with the value being the index of the current page.

### `get_paginated_urls(view_list, page_manager, app_name="") : list of django path() objects`

Pass a list of Django Views which inherit `PaginatedMixin` and a `PageManger` subclass to generate a Django URL conf that instantiates the given views with the URLs and names defined in the `PageManager` and includes context information to paginate the pages in the order given.

`raises PageViewCountMismatchError` if the `page_manager` does not have the same number of pages as there are views in the `view_list`

`raises NoPagesFoundError` if an `AttributeError` is encountered (most likely `page_manager` does not inherit `PageManager`)

`raises NonPaginatedViewError` if a `TypeError` is encountered (most likely one of the views does not inherit `PaginatedMixin`)

# Django Template Tags
Located in `/shared/templatetags`. The module `shared.templatetags.common_extras` is included in the website settings as a location Django should find extra template tags. Currently, there are two filter tags defined in this file. For more information about custom template tags, see the official [Django documentation](https://docs.djangoproject.com/en/2.2/howto/custom-template-tags/)

### `subtract(a, b)`
Returns a-b

### `list_index(l, i)`
Returns l[i]

# Django Templates
Located in `/shared/templates`. There are a number of Django templates included in the CyberEd project which should be used across modules to keep consistent styling and header/fooger/pagination behavior.

## Header and Footer Templates
The following templates define everything needed for the `<head>`, `<header>` and `<footer>` tags; when using them, all you need to do is use the Django `{% include %}` tag to pull them into your html at the top and bottom, respectively.

### `head.html`
Includes the following, in order
* Opening HTML tag
* `<head>` tag, including requests for the images and common CSS files used in CyberEd
* Opening `<body>` tag with classes `d-flex` and `flex-column`
* `<header>` block, standard with site header
* Opening `<div>` tag with classes `container` and  `flex-grow-1`

### `footer.html`
Includes the following, in order
* Closing `</div>` for the page
* An empty `<div></div>` with the class `py-2` to create a margin before the footer
* A `<footer>`, with the classes `footer`, `mt-auto`, a nd `bg-light`. This footer contains some links to the project and sponsors
* Closing `</body>` and `</html>` tags

### Example
To create an empty page with the standard CyberEd header and footer, put the following lines in your HTML file. All content on the page should go between them

```html
{% include "includes/head.html" %}

{% include "includes/footer.html" %}
```

## Pagination
The template `paginator.html` is intended to be used in conjunction with the pagination functions and mixins defined in the Python reference above. It can be included at the bottom of the page before the footer with 

```html
{% include "includes/paginator.html" %}
```
The paginator utilizes the [Bootstrap pagination](https://getbootstrap.com/docs/4.0/components/pagination/) button list to produce a row of buttons. Currently, it does not wrap on small screens; so if there are a large number of pages in your module, you may want to configure your views to exclude the numeric buttons between the 'next' and 'previous' buttons.

There is no harm in including the paginator without using the pagination code. If the `paginator` context value is not defined in Django context, the template will do nothing on the page.

## Advanced Usage
Most of the templates listed above don't directly contain the content listed, but instead include other shared templates. Exploring the exact structure of these files is left as an exercise for the developer; but this approach was taken so that developers can easily include parts of the pre-built templates without begin required to use all of them. The most likely use-case for this scenario is to include extra CSS or Scripts for a page. To include CSS other than the default ones, replace `{% include "includes/head.html" %}` with the following at the top of your page:
```html
{% load static %}
{% include "includes/html_start.html" %}

<head>
    {% include "includes/head/content.html" %}

    <!-- Add links for your own css, links, images, etc here -->
</head>

{% include "includes/page/page_start.html" %}
```

# CSS
Located in `/shared/static`. Both of the following CSS files are included automatically by the defined Django header templates

## Style Classes : `/shared/static/common.css`
### `body`
Forces a minimum height for pages on the site

### `body > div.container`
Adds the GenCyber image as a watermark on all pages

### `img.branding` 
Used for branding images

### `img.sponsor`
Used for sponser images

### `.icon`
Used for icon images (Like GitHub)

## Spacing Classes : `/shared/static/spacing.css`
Extends the [Bootstrap spacing](https://getbootstrap.com/docs/4.0/utilities/spacing/) classes and adds a spacing level 6 which follows the same naming conventions (`my-6`,`pt-6`...)
