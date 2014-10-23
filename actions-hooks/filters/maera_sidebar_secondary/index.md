## What does this filter do?

This filter will add a sidebar/widget area to the secondary area.


## Why do I want to use it?

You may want to use this filter to add additional widget areas.

## Example:

{% highlight php linenos=table %}
<?php
function maera_sidebar_secondary() {
	$sidebar_secondary = Timber::get_widgets( 'secondary_widget_area' ); //Requires Timber/Twig
	return $sidebar_secondary;
}
add_filter( 'maera/sidebar/secondary', 'maera_sidebar_secondary' );
?>
{% endhighlight %}
