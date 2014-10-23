## What does this filter do?

This filter will change or add the class to the main container.

## Why do I want to use it?

You may want to use this filter to change the width of the container or to append a certain CSS class.

## Example:

{% highlight php linenos=table %}
<?php
function maera_container_class() {
	$class_setting = get_theme_mod('kirki_container_responsive','');
	if ( $class_setting  == 1){
		$main_class = 'container'; // Bootstrap responsive fixed container class.
	} else {
		$main_class = 'container-fluid'; // Bootstrap fluid full-width container class.
	}
	return $main_class;
}
add_filter( 'maera/container_class', 'maera_container_class' );
?>
{% endhighlight %}
