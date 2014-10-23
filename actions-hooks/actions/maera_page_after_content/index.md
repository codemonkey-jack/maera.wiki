## What does this action do?

This action will fire at the end of the page content on pages only.

## Why do I want to use it?

You may want to use this action to give a description about the page, or to even thank the user for reading the page.

## Example:

{% highlight php linenos=table %}
<?php
function maera_after_page_content() {
    echo '<div class="thanks"><p>Thank you for reading!</p></div>';
}
add_action('maera/page/after_content', 'maera_after_page_content');
?>
{% endhighlight %}

> **This action is:** *in the loop*.
