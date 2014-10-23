## What does this filter do?

This filter will return breadcrumb trail items.

## Why do I want to use it?

You may want to use this filter to append additonal items.

## Example:

{% highlight php linenos=table %}
<?php
function maera_breadcrumb_item() {
	$breadcrumb_item = '<a href="#">Return Home</a>';
	return $breadcrumb_item;
}
add_filter( 'maera/breadcrumb_trail', 'maera_breadcrumb_item' );
?>
{% endhighlight %}
