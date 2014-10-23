## What does this action do?

This action will trigger at the very top of the content index.

## Why do I want to use it?

You may want to use this action to insert a banner image, or output the content of a shortcode.

## Example:

{% highlight php linenos=table %}
<?php
function maera_index_shortcode() {
	echo do_shortcode( '[contact-form-7 id="1" title="Contact"]' );
}
add_action('maera/index/begin', 'maera_index_shortcode');
?>
{% endhighlight %}

> **This action is:** *out of the loop*.
