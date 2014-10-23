## What does this filter do?

This filter will change the breadcrumb trail arguments.

## Why do I want to use it?

You may want to use this filter change the breadcrumb behavior.

## Example:

{% highlight php linenos=table %}
<?php
function maera_breadcrumb_options() {
	$breadcrumb_options = array(
		'container'       => 'div',   // The container to use for breadcrumbs.
		'separator'       => '&#47;', // Breadcrumb separator.  We recommend using an HTML code for this.  Defaults to: /
		'before'          => '',      // Content to be shown before the breadcrumbs.
		'after'           => '',      // Content to be shown after the breadcrumbs.
		'show_on_front'   => true,    // Specify whether or not breadcrumbs are shown on the front page; boolean.
		'network'         => false,   // Specify whether or not breadcrumbs are shown on Networked sites; boolean.
		//'show_edit_link'  => false,
		'show_title'      => true,    // Show the title of the article or page in the breadcrumbs; boolean.
		'show_browse'     => true,    // Show the browse crumb in the list; boolean.
		'echo'            => true,    // Echo the content; boolean.
	)
	return $breadcrumb_options;
}
add_filter( 'maera_breadcrumb_trail_args', 'maera_breadcrumb_options' );
?>
{% endhighlight %}
