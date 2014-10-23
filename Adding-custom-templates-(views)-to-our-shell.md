Since Maera uses [twig](http://twig.sensiolabs.org/) we were able to do some fancy stuff, allowing you to include your own templates in plugins. The templates reside in the `views` folder.

You can see the default views in the [theme's views folder](https://github.com/presscodes/maera/tree/master/views)

Of course you can customize that, and build a different structure for your own shell.  However, this is the default structure that will be used if you only choose to customize a couple of these files.

Maera will automatically look for a `/views` folder first in the folder of your shell, and if it doesn't find one of the required files in there, it will automatically fallback to the default template views from the theme's views folder.
