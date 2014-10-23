## What does this filter do?

This filter will change the primary section class.

## Why do I want to use it?

You may want to use this filter to add an additonal class to the primary section.  This will be useful if developing with CSS frameworks.

## Example:

{% highlight php linenos=table %}
<?php
function maera_primary_class() {
	$primary_section_class = 'primary';
	return $primary_section_class;
}
add_filter( 'maera/section_class/primary', 'maera_primary_class' );
?>
{% endhighlight %}
