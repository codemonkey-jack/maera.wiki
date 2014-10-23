## What does this action do?

This action will fire when the entry has completed loading.

## Why do I want to use it?

You may want to use this action to append text to the bottom of each entry.

## Example:

{% highlight php linenos=table %}
<?php
function maera_entry_footer_content() {
	?>
	<div class="about_the_author">
		<p><?php get_the_author(); ?> writes blog posts for our company and is a nice person.</p>
	</div>
	<?php
}
add_action( 'maera/entry/footer', 'maera_entry_footer_content' );
?>
{% endhighlight %}

> **This action is:** *in the loop*.
