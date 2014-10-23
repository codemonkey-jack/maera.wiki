## What does this action do?

This action will trigger at the top of the article content.

## Why do I want to use it?

You may want to use this action to insert an advertisement, or even content disclaimers.

## Example:

{% highlight php linenos=table %}
<?php
function maera_article_disclaimer() {
    echo '<div class="disclaimer"><p class="strong">DISCLAIMER:</p> The content of this article may not be suitable for individuals under the age of 13.</div>';
}
add_action('maera/in_article_top', 'maera_article_disclaimer');
?>
{% endhighlight %}

> **This action is:** *in the loop*.
