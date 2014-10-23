## What does this action do?

This action will fire when the post content has finished rendering.

## Why do I want to use it?

You may want to use this action to inject content for when the user reaches the bottom of the post.

## Example:

{% highlight php linenos=table %}
<?php
function maera_after_content() {
?>
	<div class="thank_you">
		<p><?php _e( 'Thank you for reading my post!', 'maera' ); ?></p>
	</div>
<?php
}
add_action( 'maera/content/after', 'maera_after_content' );
?>
{% endhighlight %}

> **This action is:** *out of the loop*.
