## What does this filter do?

This filter will change the output of the post title.

## Why do I want to use it?

You may want to use this filter to add icons or other additional text to post titles.

## Example:

{% highlight php linenos=table %}
<?php
function maera_title_icons() {
	if ( get_theme_mod( 'kirki_title_icons', '' ) ) {
		$title_icon = '<img src=/icons/title.png' alt="{{post.title}}">;
		return $title_icon;
	}
}
add_filter( 'maera/title', 'maera_title_icons' );
?>
{% endhighlight %}
