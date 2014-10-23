## What does this action do?

This action will fire when the options have been saved.

## Why do I want to use it?

You may want to use this action to trigger the compiler, or even inform the user that the options have been saved through a modal window.

## Example:

{% highlight php linenos=table %}
<?php
function maera_options_saved() {
	?>
	<div class="updated">
		<p><?php _e( 'The options have been saved!', 'maera' ); ?></p>
	</div>
	<?php
}
add_action( 'maera/admin/save', 'maera_options_saved' );
?>
{% endhighlight %}

> **This action is:** *out of the loop*.
