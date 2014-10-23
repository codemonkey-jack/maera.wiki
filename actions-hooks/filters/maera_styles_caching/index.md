## What does this filter do?

This filter will enable or disable styles caching.

## Why do I want to use it?

You may want to use this filter to enable caching for development purposes.

## Example:

{% highlight php linenos=table %}
<?php
function maera_caching() {
	if ( 0 == @$theme_options['dev_mode'] ) {
		return true;
	}
}
add_filter( 'maera/styles/caching', 'maera_' );
?>
{% endhighlight %}
