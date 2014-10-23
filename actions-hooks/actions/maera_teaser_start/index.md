## What does this action do?

This action will trigger at the beginning of the post teaser.

## Why do I want to use it?

You may want to use this action to add an image to the post teaser, such as the post featured image.

## Example:

{% highlight php linenos=table %}
<?php
function maera_teaser_start() {
	if ( has_post_thumbnail() ) : ?>
	<a href="<?php the_permalink(); ?>" title="<?php the_title_attribute(); ?>">
	<?php the_post_thumbnail(); ?>
	</a>
<?php endif;
}
add_action('maera/teaser/start', 'maera_teaser_start');
?>
{% endhighlight %}

> **This action is:** *in the loop*.
