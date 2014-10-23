## What does this filter do?

This filter will change the height of featured images.

## Why do I want to use it?

You may want to use this filter to change the height of featured images.  This may be useful when creating fluid, concise layouts.

## Example:

{% highlight php linenos=table %}
<?php
function maera_featured_image_height() {
	$image_height = get_theme_mod( 'kirki_featured_height', '' );
	return $image_height;
}
add_filter( 'maera/image/height', 'maera_featured_image_height' );
?>
{% endhighlight %}
