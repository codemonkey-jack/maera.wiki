## What does this filter do?

This filter will return the featured image display value.

## Why do I want to use it?

You may want to use this filter to hide or show featured images on certain post types.

## Example:

{% highlight php linenos=table %}
<?php
function maera_featured_image_display() {
	if ( is_page ) { // Hide featured images on pages.
		$image_display = 0;
		return $image_display;
	}
}
add_filter( 'maera/image/display', 'maera_featured_image_display' );
?>
{% endhighlight %}
