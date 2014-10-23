## What does this action do?

This action will fire at the very end of the content index

## Why do I want to use it?

You may want to use this action to insert text at the bottom of the content index, or even a banner.

## Example:

{% highlight php linenos=table %}
<?php
function maera_index_end() {
    echo '<p>Click the links below to read more articles!</p>';
}
add_action('maera/index/end', 'maera_index_end');
?>
{% endhighlight %}

> **This action is:** *out of the loop*.
