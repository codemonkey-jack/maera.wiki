## What does this filter do?

This filter will return a list of bbPress breadcrumb items.

## Why do I want to use it?

You may want to use this filter to append additional items or alter the output.

## Example:

{% highlight php linenos=table %}
<?php
function maera_add_bbpress_breadcrumb() {
	$bbtrail_item = '<a href="#">Return Home</a>';
	return $bbtrail_item;
}
add_filter( 'maera_breadcrumb_trail_get_bbpress_items', 'maera_add_bbpress_breadcrumb' );
?>
{% endhighlight %}
