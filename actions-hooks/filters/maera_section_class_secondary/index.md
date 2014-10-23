## What does this filter do?

This filter will change or add a class to the secondary section.

## Why do I want to use it?

You may want to use this filter to add an additonal class to the secondary section.  This will be useful if developing with CSS frameworks.

## Example:

{% highlight php linenos=table %}
<?php
function maera_secondary_class() {
	$secondary_section_class = 'secondary';
	return $secondary_section_class;
}
add_filter( 'maera/section_class/secondary', 'maera_secondary_class' );
?>
{% endhighlight %}
