## What does this filter do?

This filter will return the URL of the stylesheet.

## Why do I want to use it?

You may want to use this filter to change or otherwise obtain the value of the stylesheet url, which may be useful for defining globals.

## Example:

{% highlight php linenos=table %}
<?php
function maera_stylesheet_url() {

	$stylesheet_url = self::file( 'url' );
	return $stylesheet_url;
}
add_filter( 'maera/stylesheet/url', 'maera_stylesheet_url' );
?>
{% endhighlight %}
