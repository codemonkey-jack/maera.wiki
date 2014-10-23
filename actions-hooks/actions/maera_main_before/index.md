## What does this action do?

This action will fire at the beginning of the main content section, just after the primary content wrapper.

## Why do I want to use it?

You may want to use this action to insert a customized page image.

## Example:

{% highlight php linenos=table %}
<?php
function maera_before_main() {
    echo '<img class="about-image" src="/wp-content/uploads/about.png" alt="Welcome to the About page" />';
}
add_action('maera/main/before', 'maera_before_main');
?>
{% endhighlight %}

> **This action is:** *out of the loop*.
