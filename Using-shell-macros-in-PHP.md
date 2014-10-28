Normally shell macros can **only** be used in your twig files and there's no way to pass them to PHP so that you can use them.  
However, in some cases you may want to get for example the button classes that are set from the shell macros so that you may pass them to a filter in PHP.

For this reason we now have the `maera_get_echo()` function that you can use. It's a simple function that looks like this:

```php
/**
 * Return the value of an echo.
 * example: maera_get_echo( 'function' );
 */
function maera_get_echo( $function ) {

	ob_start();
	$function();
	$get_echo = ob_get_clean();
	return $get_echo;

}
```

So in order to get the value of the buttons and pass them to the`example_filter` filter, you'll have to do the following:

```php
<?php
/**
 * Get the button classes from the edd-button-classes.twig file
 */
function get_button_class() {

	$context = Timber::get_context();
	Timber::render( array( 'button-classes.twig', ), $context, apply_filters( 'maera/timber/cache', false ) );

}

function add_button_class( $defaults ) {

	$defaults['class'] =  maera_get_echo( 'get_button_class' );
	return $defaults;

}
add_filter( 'example_filter', 'add_button_class' );
?>
```

DOo't forget to create the `button-classes.twig` file that you defined above!  
It should look something like this:

```twig
{% import "shell.html.twig" as shell %}
{{ shell.button_classes( "primary", "large" ) }}
```