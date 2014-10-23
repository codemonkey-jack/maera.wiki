## What does this action do?

This action will fire at the very top of the post content, just before the post title.

## Why do I want to use it?

You may want to use this action to insert text such as a disclaimer.

## Example:

{% highlight php linenos=table %}
<?php
function maera_post_top() {
	echo '<p class="label label-warning disclaimer">Attention! Tutorials found here are for advanced users.</p>';
}
add_action('maera/single/top', 'maera_post_top');
?>
{% endhighlight %}

> **This action is:** *in the loop*.
