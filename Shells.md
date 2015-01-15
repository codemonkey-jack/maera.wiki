# What Shells are

Shells can be built as plugins and allow you to completely custom-code your own theme, overriding the default templates of the theme as well as its stylesheets and other scripts.

The default templates of the theme already include a lot of hooks and actions you can use, allowing for a sane markup, SEO-optimization and easy to modify using a [shell macros](/docs/shells/macros/) file.

# Building a Shell

Maera makes it easy to create new shells.

The recommended method to create a new shell is by writing a custom WordPress plugin.

The first step will be to create our main plugin file. In this case we will call this file `shell.php` and add the following code in it:

```php
<?php
/*
Plugin Name:         Example Shell
Description:         This is just an example of how to build a shell plugin for the Maera theme
Version:             0.1
Author:              me
Author URI:          http://example.com
*/

define( 'MAERA_EXAMPLE_SHELL_URL', plugins_url( '', __FILE__ ) );
define( 'MAERA_EXAMPLE_SHELL_PATH', dirname( __FILE__ ) );

/**
 * Include the shell
 */
function maera_shell_example_include( $shells ) {

	// Add our shell to the array of available shells
	$shells[] = array(

		// Alphanumeric (lowercase name of our shell)
		'value' => 'example',

		// The full name of our shell.
		// This will be used in the shell selection option in the dashboard
		'label' => 'Example',

		// The name of our Shell Class.
		// We're going to include everything concerning our shell there.
		'class' => 'Maera_Example_Shell',

	);

	return $shells;

}
// Add our shell to the list of available shells
add_filter( 'maera/shells/available', 'maera_shell_bootstrap_include' );

/**
 * Next we will build our main shell class which will contain all the functionality of our shell.
 * We will be loading our stylesheets, scripts and anything else required by our shell here.
 */

/**
 * The Shell
 */
class Maera_Example_Shell {

	private static $instance;

	/**
	 * Add any actions & filters we may be using.
	 * This is where you'll probably be executing any custom functions that you add to this class.
	 * These are executed as soon as the class is instantiated.
	 */
	private function __construct() {

		do_action( 'maera/shell/include_modules' );

		// CAUTION: DO NOT DELETE THIS.
		if ( ! defined( 'MAERA_SHELL_PATH' ) ) {
			define( 'MAERA_SHELL_PATH', dirname( __FILE__ ) );
		}

	}

	/**
	 * This is required to instantiate our shell.
	 * CAUTION, DO NOT DELETE THIS FUNCTION.
	 */
	public static function get_instance() {
		if ( null == self::$instance ) {
			self::$instance = new self;
		}

		return self::$instance;
	}

}
?>
```

You can extend that class and create your own methods and functions but the above code is the bare minimum to create and use a new shell. 
From that point on it's all up to your inspiration!