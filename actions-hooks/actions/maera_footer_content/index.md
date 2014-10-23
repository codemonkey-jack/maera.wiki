## What does this action do?

This action will trigger when the footer content has loaded

## Why do I want to use it?

You may want to use this action to add additonal widget areas or other text to the footer content area.

## Example:

{% highlight php linenos=table %}
<?php
function maera_footer_content() {
    echo '<p>Feel free to browse these other interesting links and topics!</p>';
}
add_action('maera/footer/content', 'maera_footer_content');
?>
{% endhighlight %}

> **This action is:** *out of the loop*.
