## What does this filter do?

This filter will return the width of the container class.

## Why do I want to use it?

You may want to use this filter to change the default width of the container.

## Example:

{% highlight php linenos=table %}
<?php
function maera_content_width() {
	if ( ! isset( $content_width ) ) {
		$content_width = 960;
		return $content_width;
	}
}
add_filter( 'maera/content_width', 'maera_' );
?>
{% endhighlight %}
