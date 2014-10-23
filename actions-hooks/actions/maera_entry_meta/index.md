## What does this action do?

This action will fire when the post entry meta has loaded.

## Why do I want to use it?

You may want to use this action to append extra post meta, such as in custom post types.

## Example:

{% highlight php linenos=table %}
<?php
function maera_custom_post_meta() {
	?>
	<div class="custom_post_meta_tags">
		<p>This tutorial is recommended for: <?php echo esc_html( get_post_meta( get_the_ID(), 'tutorial_level', true ) ); ?></p>
	</div>
	<?php
}
add_action( 'maera/entry/meta', 'maera_custom_post_meta' );
?>
{% endhighlight %}

> **This action is:** *in the loop*.
