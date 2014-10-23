## What does this filter do?

This filter will change the width of the featured image

## Why do I want to use it?

You may want to use this filter to change the width of featured images.  This may be useful when creating fluid, concise layouts.

## Example:

{% highlight php linenos=table %}
<?php
function maera_featured_image_width() {
	$image_width = get_theme_mod( 'kirki_featured_width', '' );
	return $image_width;
}
add_filter( 'maera/image/width', 'maera_featured_image_width' );
?>
{% endhighlight %}
