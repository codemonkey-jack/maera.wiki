## What does this action do?

This action will fire after the content on posts only.

## Why do I want to use it?

You may want to use this action to insert social sharing buttons or append text to the bottom of the post content.

## Example:

{% highlight php linenos=table %}
<?php
function maera_after_single_content() {
	?>
	<script src="http://platform.twitter.com/widgets.js" type="text/javascript"></script>
	   <a href="http://twitter.com/share" class="twitter-share-button"
		  data-url="<?php the_permalink(); ?>"
		  data-via="wpbeginner"
		  data-text="<?php the_title(); ?>"
		  data-related="maera:Maera WordPress Framework"
		  data-count="vertical">Tweet</a>
	<?php
}
add_action('maera/single/after_content', 'maera_after_single_content');
?>
{% endhighlight %}

> **This action is:** *in the loop*.
