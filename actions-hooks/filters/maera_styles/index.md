## What does this filter do?

This filter will add inline styles to the header.

## Why do I want to use it?

You may want to use this filter to add additional inline styling and CSS classes to the header.

## Example:

{% highlight php linenos=table %}
<?php
function maera_header_css() {
	$styles = '.div_class{ background: #fff; }';
	return $styles;
}
add_filter( 'maera/styles', 'maera_header_css' );
?>
{% endhighlight %}
