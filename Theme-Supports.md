When building your own shell, you can activate parts of the Maera framework using theme supports.  
Theme supports provide functionality and classes that you can use in your shells without requiring you to write your own code, thus taking advantage of Maera's structure.  

Theme supports are usually loaded using the `after_setup_theme` action.  
In addition to the default [theme features](http://codex.wordpress.org/Theme_Features) Kirki includes the following extra features:

```php
<?php

function my_theme_supports() {

	// Add color calculations support
	// Please note that this uses the 'jetpack_color' class.
	// More info on that class here: https://github.com/Automattic/jetpack/blob/master/_inc/lib/class.color.php
	add_theme_support( 'maera_color' );

	// Add the tonesque library
	add_theme_support( 'tonesque' );

	// Add site-logo support
	add_theme_support( 'site-logo' );

	// Add breadcrumbs support
	add_theme_support( 'breadcrumbs' );

	// Add Less Compiler support
	add_theme_support( 'less_compiler' )

	// Add SASS/SCSS Compiler support
	add_theme_support( 'sass_compiler' )

}
add_action( 'after_setup_theme', 'my_theme_supports' );

?>
```

You can find the list of theme_supports provided by Maera below:

## Color calculations

If you need to do some color calculations performed, you can use Jetpack's color calculations class. If [Jetpack](https://wordpress.org/plugins/jetpack/) is not installed, then we include this class on the theme core to reduce dependencies.  
To include this feature you can use  
`add_theme_support( 'maera_color' );`

## Tonesque

If you need to retrieve the main color of an image and perform calculations based on that color, you can use Jetpack's [Tonesque library](https://github.com/Automattic/jetpack/blob/master/_inc/lib/tonesque.php). If [Jetpack](https://wordpress.org/plugins/jetpack/) is not installed, then we include this class on the theme core to reduce dependencies. Please note that when this is used, the color calculations class is also included.  
To include this feature you can use  
`add_theme_support( 'tonesque' );`


## Site Logo

Maera uses [JetPack's site-logo addon](http://jetpack.me/support/site-logo/). This way we're trying to standardize site logos usage across all shells.  
To include this feature you can use  
`add_theme_support( 'site-logo' );`


## Breadcrumbs

When you add support for breadcrumbs, the [Breadcrumb-Trail](https://wordpress.org/plugins/breadcrumb-trail/) plugin is required to be downloaded. You can then use the plugin's arguments to configure it following the [instructions here](https://github.com/justintadlock/breadcrumb-trail#usage).  
To include this feature you can use  
`add_theme_support( 'breadcrumbs' );`


## Compilers

You can include .less and .scss compilers if your shells requires it. If you do, then the [Compilers plugin](https://wordpress.org/plugins/lessphp/) will be required and downloaded on your site.
To include this feature you can use  
`add_theme_support( 'less-compiler' );`  
or  
`add_theme_support( 'sass-compiler' );`  