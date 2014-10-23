## What does this filter do?

This filter will add custom LESS and SASS to the compiler.

## Why do I want to use it?

You may want to use this filter to define your own LESS variables, and add them to the compiler so your styles are compiled with the main stylesheet.

## Example:

{% highlight php linenos=table %}
<?php
function maera_my_custom_less() {
	$variable1 = get_theme_mod( 'kirki_color_setting_1', '' );
 	$custom_less = '.class( @color-primary:'.$variable1.' )';
 	return $custom_less;
}
add_filter( 'maera/compiler', 'maera_my_custom_less' );
?>
{% endhighlight %}
