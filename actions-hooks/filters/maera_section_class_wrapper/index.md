## What does this filter do?

This filter will change or add a class to the wrapper section.

## Why do I want to use it?

You may want to use this filter to add an additonal class to the wrapper section.  This will be useful if developing with CSS frameworks.

## Example:

{% highlight php linenos=table %}
<?php
function maera_wrapper_class() {
	$wrapper_section_class = 'wrapper';
	return $wrapper_section_class;
}
add_filter( 'maera/section_class/wrapper', 'maera_wrapper_class' );
?>
{% endhighlight %}
