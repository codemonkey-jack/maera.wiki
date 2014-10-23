## What does this action do?

This action will fire at the very end of the footer content.

## Why do I want to use it?

You may want to use this action to add additional text or adding a logo to the footer.

## Example:

{% highlight php linenos=table %}
<?php
function maera_footer_end() {
    echo '<p>This site is owned by the Acme Corporation</p>';
}
add_action('maera/footer/end', 'maera_footer_end');
?>
{% endhighlight %}

> **This action is:** *out of the loop*.
