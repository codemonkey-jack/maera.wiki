## What does this action do?

This action will fire just before the main section wrapper.

## Why do I want to use it?

You may want to use this action to insert a jumbotron or other "call to action" area.

## Example:

{% highlight php linenos=table %}
<?php
function maera_before_wrapper() {
	?>
	<div class="jumbotron">
  		<h1>Hello, everyone!</h1>
		<p>Welcome to my website</p>
  		<p><a class="btn btn-primary btn-lg" role="button">Read more</a></p>
	</div>
	<?php
}
add_action('maera/wrap/before', 'maera_before_wrapper');
?>
{% endhighlight %}

> **This action is:** *out of the loop*.
