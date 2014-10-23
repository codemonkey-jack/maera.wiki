## What does this action do?

This action will fire before the post content begins rendering.

## Why do I want to use it?

You may want to use this action to insert an advertisement above your content.

## Example:

{% highlight php linenos=table %}
<?php
function maera_before_content() {
?>
	<div class="advertisement">
		<script async src="//pagead2.googlesyndication.com/pagead/js/adsbygoogle.js"></script>
		<!-- Maera Example Ad -->
		<ins class="adsbygoogle"
			style="display:inline-block;width:728px;height:90px"
			data-ad-client="ca-pub-8705735943049034"
			data-ad-slot="8648322514"></ins>
		<script>
		(adsbygoogle = window.adsbygoogle || []).push({});
		</script>
	</div>
<?php
}
add_action( 'maera/content/before', 'maera_before_content' );
?>
{% endhighlight %}

> **This action is:** *out of the loop*.
