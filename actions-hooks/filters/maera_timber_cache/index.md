## What does this filter do?

This filter will

## Why do I want to use it?

You may want to use this filter to

## Example:

{% highlight php linenos=table %}
<?php
function maera_timber_caching() {
	if ( 0 == @$theme_options['dev_mode'] ) {
		Timber::$cache = true;
	}
}
add_filter( 'maera/timber/cache', 'maera_timber_caching' );
?>
{% endhighlight %}
