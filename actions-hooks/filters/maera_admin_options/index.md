## What does this filter do?

This filter will add items to the Admin Theme Options page.

## Why do I want to use it?

You may want to use this filter to add aditional options. However, theme specific customization options should use the customizer and not the options page.

## Example:

{% highlight php linenos=table %}
<?php
function maera_add_admin_options() {
	$shell_settings = array(
		'dev_mode' => 1,
		'cache' => 0,
	);
	return $shell_settings;
}
add_filter( 'maera/admin/options', 'maera_add_admin_options' );
?>
{% endhighlight %}
