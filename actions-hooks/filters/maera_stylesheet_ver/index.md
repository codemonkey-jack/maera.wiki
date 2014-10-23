## What does this filter do?

This filter will return the version of the stylesheet/theme.

## Why do I want to use it?

You may want to use this filter to vchange or otherwise obtain the value of the stylesheet/theme version, which may be useful for defining globals.

## Example:

{% highlight php linenos=table %}
<?php
function maera_theme_version() {
	$theme_version = '1.0';
	return $theme_version;
}
add_filter( 'maera/stylesheet/ver', 'maera_theme_version' );
?>
{% endhighlight %}
