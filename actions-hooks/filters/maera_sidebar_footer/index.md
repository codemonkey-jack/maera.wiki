## What does this filter do?

This filter will add a sidebar/widget area to the footer.

## Why do I want to use it?

You may want to use this filter to add additional widget areas.

## Example:

{% highlight php linenos=table %}
<?php
function maera_sidebar_footer() {
	$sidebar_footer = Timber::get_widgets( 'footer_widget_area' ); //Requires Timber/Twig
	return $sidebar_footer;
}
add_filter( 'maera/sidebar/footer', 'maera_sidebar_footer' );
?>
{% endhighlight %}
