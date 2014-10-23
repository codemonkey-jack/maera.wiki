## What does this filter do?

This filter will add or change text before the widget title.

## Why do I want to use it?

You may want to use this filter to wrap the widget title in an additonal container or label.

## Example:

{% highlight php linenos=table %}
<?php
function maera_widget_title_before() {
	$widget_title_before = '<p class="label label-default">';
	return $widget_title_before;
}
add_filter( 'maera/widgets/title/before', 'maera_widget_title_before' );
?>
{% endhighlight %}
