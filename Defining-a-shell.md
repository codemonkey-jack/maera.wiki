Maera makes it easy to create new shells.

The recommended method to create a new shell is by writing a custom WordPress plugin.

The first step will be to create our main plugin file. In this case we will call this file shell.php  
It would be best if you could keep the same file structure in your own shells to ensure better consistency.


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

// Include our shell class.
require_once MAERA_EXAMPLE_SHELL_PATH . '/class-Maera_Example.php';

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
class Maera_Example {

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

		// Define our compiler.
		$compiler = null;

		// Enqueue the scripts
		add_action( 'wp_enqueue_scripts', array( $this, 'scripts' ), 110 );

		// Add the shell Timber modifications
		add_filter( 'timber_context', array( $this, 'timber_extras' ) );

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

	/**
	 * Register all scripts and additional stylesheets (if necessary).
	 */
	function scripts() {

		wp_register_style( 'example-css', MAERA_EXAMPLE_SHELL_URL . '/assets/css/style.css' );
		wp_enqueue_style( 'example-css' );

		wp_register_script( 'example-js', MAERA_EXAMPLE_SHELL_URL . '/assets/js/main.js', false, null, false );
		wp_enqueue_script( 'example-js' );

	}

	/**
	 * Timber extras.
	 * Include any customisations that our shell requires to handle our twig template files.
	 */
	function timber_extras( $data ) {

		$data['singular']['image']['switch'] = true;
		$data['singular']['image']['width']  = 550;
		$data['singular']['image']['height'] = 300;

		$data['archives']['image']['switch'] = true;
		$data['archives']['image']['width']  = 550;
		$data['archives']['image']['height'] = 300;

		return $data;
	}

}
?>
```

You can extend that class and create your own methods and functions.