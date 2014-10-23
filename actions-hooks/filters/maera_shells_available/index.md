## What does this filter do?

This filter will return a list of available shells to use with Maera.

## Why do I want to use it?

You may want to use this filter to add your shell to the list of available shells.

## Example:

{% highlight php linenos=table %}
<?php
function maera_my_shell() {
	$shells[] = array(
		'value' => 'my-shell', // Add our shell to the array of available shells
	)
	return $shells;
}
add_filter( 'maera/shells/available', 'maera_my_shell' );
?>
{% endhighlight %}
