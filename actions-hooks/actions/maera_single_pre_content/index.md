## What does this action do?

This action will trigger at the beginning of a posts content, after the post meta tags.

## Why do I want to use it?

You may want to use this action to insert a gallery shortcode.

## Example:

{% highlight php linenos=table %}
<?php
function maera_pre_post_content() {
	echo do_shortcode( '[gallery]' );
}
add_action('maera/single/pre_content', 'maera_pre_post_content');
?>
{% endhighlight %}

> **This action is:** *in the loop*.
