## What does this action do?

This action will fire before the footer begins to load.

## Why do I want to use it?

You may want to use this action to add widget areas or an advertisement before the footer.

## Example:

{% highlight php linenos=table %}
<?php
function maera_before_footer() {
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
add_action( 'maera/footer/before', 'maera_before_footer' );
?>
{% endhighlight %}

> **This action is:** *out of the loop*.
