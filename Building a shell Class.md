Our main shell class will contain all the functionality of our shell. 
We will be loading our stylesheets, scripts and anything else required by our shell here.

```php
<?php

/**
 * The Shell
 */
class Maera_Framework_Core {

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