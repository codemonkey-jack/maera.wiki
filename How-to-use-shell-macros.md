# How to use macros in your templates

There are many CSS frameworks out there like for example Bootstrap, Foundation, Pure and lots more. Each one of them defines a grid, buttons, alert messages and a lot of other things using its unique HTML structure, CSS class names etc.

We wanted to have a mechanism that will allow our plugins to be framework-agnostic, so if you write something in a plugin it can work no matter what shell/css-framework you use on your site.

Below you can find a list of the available macros and how to properly use them. If you're a developer and you want to write your own shell, please refer to the twig documentation and the stock shell.html.twig as an example.

-----------------------------------------------------------------------

## Grid

### open_container

Many frameworks require a container, so we're using this to open containers.

syntax:

```twig
{{ shell.open_container(element, id, extra_classes, properties) }}
```
* `element`: can be any valid html element like `'div'`, `'section'` etc.  
* `id`: the HTML ID that will be assigned to your container.  
* `extra_classes`: any CSS classes that will be assigned to your element.  
* `properties`: any extra markup that you want to add like for example schema.org definitions.

### close_container

Closes the container element that `open_container` opens.

syntax:

```twig
{{ shell.close_container(element) }}
```
* `element`: can be any valid html element like `'div'`, `'section'` etc.  

### open_row

similar to [open_container](#open_container) but for rows instead of containers.

Syntax:

```twig
{{ shell.open_row(element, id, extra_classes, properties) }}
```

### close_row

similar to [close_container](#close_container) but for rows instead of containers.

Syntax:

```twig
{{ shell.close_row(element) }}
```

### open_col

Creates columns defined by your CSS framework.

Syntax:

```twig
{{ open_col(element, sizes, id, extra_classes, properties) }}
```
* `element`: can be any valid html element like `'div'`, `'section'` etc. 
* `sizes` an array of sizes. example: `{mobile:12,tablet:6,medium:4,large:2}`. This will take care of breakpoints etc if the active shell is responsive using breakpoints. You could of course only define the medium size if you want using `{medium:6}`
* `id`: the HTML ID that will be assigned to your container.  
* `extra_classes`: any CSS classes that will be assigned to your element.  
* `properties`: any extra markup that you want to add like for example schema.org definitions.

### close_col

similar to [close_container](#close_container) but for rows instead of containers.

Syntax:

```twig
{{ shell.close_col(element) }}
```

### column_classes

In case you don't want to use the automatic [open_col](#open_col) macro and you simply want to get the grid classes for the sizes you define, you can use this macro.
It will return the css classes depending on the sizes you enter.  
It accepts an array and the syntax is identical to the `sizes` argument of the [open_col](#open_col) macro.  

Syntax:

```twig
{{ shell.column_classes(sizes) }}
```

-----------------------------------------------------------------------

## Buttons

### make_dropdown_button

A lot of CSS frameworks include button dropdowns. This is how you can use them in your own twig files:

Syntax: 

```twig
{{ shell.make_dropdown_button(color, size, type, extra, label, content) }}
```

* `color`: color can be one of these: `'default', 'primary', 'success', 'info', 'warning', 'danger'`. Default is traditionaly gray, primary is blue, success green, info teal, warning orange and danger red. These colors are of course not mandatory but these are the colors traditionally used to convey their nature.
* `size`: can be one of the following: `'extra-small', 'small', 'medium', 'large', 'extra-large'`.
* `type`: some css frameworks also have a type that you can use
* `extra`: any extra classes you want to assign to the button
* `label`: the label of the dropdown button
* `content`: the content of the actual dropdown.

### button_classes

Returns the CSS classes for buttons.

Syntax:

```twig
{{ shell.button_classes(color, size, type, extra) }}
```

* `color`: color can be one of these: `'default', 'primary', 'success', 'info', 'warning', 'danger'`. Default is traditionaly gray, primary is blue, success green, info teal, warning orange and danger red. These colors are of course not mandatory but these are the colors traditionally used to convey their nature.
* `size`: can be one of the following: `'extra-small', 'small', 'medium', 'large', 'extra-large'`.
* `type`: some css frameworks also have a type that you can use
* `extra`: any extra classes you want to assign to the button

### button_group_classes

Syntax:

```twig
{{ shell.button_group_classes(size, type, extra) }}
```

Arguments are the same as in the [button_classes](#button_classes) macro.

-----------------------------------------------------------------------

## Alerts

### alert

Creates an alert message on the page.

Syntax:

```twig
{{ shell.alert(type, message, id, class, close) }}
```

* `type`: type can be one of these: `'default', 'primary', 'success', 'info', 'warning', 'danger'`. Default is traditionaly slightly green, primary is blue, success green, info teal, warning orange and danger red. These colors are of course not mandatory but these are the colors traditionally used to convey their nature.
* `message`: the actual message that you want to print.
* `id` if you want to assign a CSS id to that alert message, you can do it here.
* `class`: any additional classes you want to assign to this error message
* `close`: if set to `true`, adds a xlose button to the alert message.

-----------------------------------------------------------------------

## Panels

### open_panel

Creates a panel. Panels are simply wrapper divs for your content because sometimes you just want to have your content visually stand-out.

Syntax:

```twig
{{ shell.open_panel(extra_classes, id) }}
```

* `extra_classes`: adds any extra classes we may want.
* `id`: the id you want to assign to this panel.

### close_panel

Closes a panel that we opened.

Syntax:

```twig
{{ shell.close_panel }}
```

### open_panel_heading

Opens a heading for our panels.

Syntax:

```twig
{{ shell.open_panel_heading(extra_classes) }}
```

* `extra_classes`: adds any extra classes we may want.

### close_panel_heading

Closes an open panel heading.

Syntax:

```twig
{{ shell.close_panel }}
```

### open_panel_body

Opens a heading for our panels.

Syntax:

```twig
{{ shell.open_panel_body(extra_classes) }}
```

* `extra_classes`: adds any extra classes we may want.

### close_panel_body

Closes an open panel body.

Syntax:

```twig
{{ shell.close_panel_body }}
```

### open_panel_footer

Opens a heading for our panels.

Syntax:

```twig
{{ shell.open_panel_footer(extra_classes) }}
```

* `extra_classes`: adds any extra classes we may want.

### close_panel_footer

Closes an open panel body.

Syntax:

```twig
{{ shell.close_panel_footer }}
```

-----------------------------------------------------------------------

## Utilities

### Clearfix

Usually inserts a div that resets all floats and clearfixes your content.

Syntax:

```twig
{{ shell.clearfix }}
```

### pagination_ul_class

Every CSS frameworks implements pagination differently. Usually all it takes is adding a different class to the pagination's `<ul>` element.

Syntax:

```twig
{{ shell. pagination_ul_class }}
```

### float_class

Most CSS frameworks have a mechanism for aligning content to the left or right.

Syntax:

```twig
{{ shell.float_class(alignment) }}
```

* `alignment`: can be `'left'` or `'right'`.

### icon

The name of the icon you want to use (provided of course that the active shell uses an iconfont). Most iconfonts have the same names for their icons (excluding their iconfont-specific prefixes).
You can use common names like for example `'facebook'`. `'twitter'` and so on. The actual icon that will be used depends on the active shell and its implementation.

Syntax:

```twig
{{ shell.icon(symbol) }}
```

* `symbol`: the name of the icon you want to use.