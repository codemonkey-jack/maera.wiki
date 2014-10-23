## What does this filter do?

This filter will add or change text after the widget title.

## Why do I want to use it?

You may want to use this filter to wrap the widget title in an additonal container or label.

## Example:

{% highlight php linenos=table %}
<?php
function maera_widget_title_after() {
	$widget_title_after = '</p>';
	return $widget_title_after;
}
add_filter( 'maera/widgets/title/after', 'maera_widget_title_after' );
?>
{% endhighlight %}
