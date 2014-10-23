## What does this action do?

This action will trigger at the end of the main content section and before the sidebars.

## Why do I want to use it?

You may want to use this action to add additional text or links to the main content section.

## Example:

{% highlight php linenos=table %}
<?php
function maera_after_main() {
    echo '<div class="notice"><a class="link-class" href="http://website.com" target="_blank">Click here to visit our partner site!</a></div>';
}
add_action('maera/main/after', 'maera_after_main');
?>
{% endhighlight %}

> **This action is:** *out of the loop*.
