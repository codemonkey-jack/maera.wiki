## What does this action do?

This action will fire when the footer has finished loading

## Why do I want to use it?

You may want to use this action to add text, such as page load times, to the very bottom of the footer.

## Example:

{% highlight php linenos=table %}
<?php
function maera_after_footer() {
	echo esc_html( get_num_queries() ); ?> queries in <?php esc_html( timer_stop(1) ); ?> seconds.<?php
}
add_action( 'maera/footer/after', 'maera_after_footer' );
?>
{% endhighlight %}

> **This action is:** *out of the loop*.
