## What does this filter do?

This filter will add a sidebar/widget area to the primary area.


## Why do I want to use it?

You may want to use this filter to add additional widget areas.

## Example:

{% highlight php linenos=table %}
<?php
function maera_sidebar_primary() {
	$sidebar_primary = Timber::get_widgets( 'primary_widget_area' ); //Requires Timber/Twig
	return $sidebar_primary;
}
add_filter( 'maera/sidebar/primary', 'maera_sidebar_primary' );
?>
{% endhighlight %}
