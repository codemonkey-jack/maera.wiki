## What does this action do?

This action will trigger at the beginning of the loop.

## Why do I want to use it?

You may want to use this action to insert a custom wrapper or container.

## Example:

{% highlight php linenos=table %}
<?php
function maera_loop_wrapper_begin() {
    echo '<!--open custom container--><div id="infinite-scroll" class="my-container">';
}
add_action('maera/in_loop/begin', 'maera_loop_wrapper_begin');
?>
{% endhighlight %}

> **This action is:** *in the loop*.
