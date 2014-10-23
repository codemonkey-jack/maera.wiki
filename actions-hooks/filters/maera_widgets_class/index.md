## What does this filter do?

This filter will return or change the class of the widget areas.

## Why do I want to use it?

You may want to use this filter to add a specific class to the widget areas.  This is useful in styling all widget areas to look similar.

## Example:

{% highlight php linenos=table %}
<?php
function maera_widget_class() {
	$my_widget_class = 'panel panel-default';
	return $my_widget_class;
}
add_filter( 'maera/widgets/class', 'maera_widget_class' );
?>
{% endhighlight %}
