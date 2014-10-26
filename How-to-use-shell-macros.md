### How to use macros in your templates

There are many CSS frameworks out there like for example Bootstrap, Foundation, Pure and lots more. Each one of them defines a grid, buttons, alert messages and a lot of other things using its unique HTML structure, CSS class names etc.

We wanted to have a mechanism that will allow our plugins to be framework-agnostic, so if you write something in a plugin it can work no matter what shell/css-framework you use on your site.

Below you can find a list of the available macros and how to properly use them. If you're a developer and you want to write your own shell, please refer to the twig documentation and the stock shell.html.twig as an example.

### open_container

Many frameworks require a container, so we're using this to open containers.

syntax:

```twig
{{ shell.open_container(element, id, extra_classes, properties) }}
```
**element**: can be any valid html element like `'div'`, `'section'` etc.  
**id**: the HTML ID that will be assigned to your container.  
**extra_classes**: any CSS classes that will be assigned to your element.  
**properties**: any extra markup that you want to add like for example schema.org definitions.

### close_container

Closes the container element that `open_container` opens.

syntax:

```twig
{{ shell.close_container(element) }}
```
**element**: can be any valid html element like `'div'`, `'section'` etc.  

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
**element**: can be any valid html element like `'div'`, `'section'` etc. 
**sizes** an array of sizes. example: `{mobile:12,tablet:6,medium:4,large:2}`. This will take care of breakpoints etc if the active shell is responsive using breakpoints. You could of course only define the medium size if you want using `{medium:6}`
**id**: the HTML ID that will be assigned to your container.  
**extra_classes**: any CSS classes that will be assigned to your element.  
**properties**: any extra markup that you want to add like for example schema.org definitions.