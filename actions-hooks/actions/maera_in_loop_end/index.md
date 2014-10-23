## What does this action do?

This action will trigger at the end of the loop.

## Why do I want to use it?

You may want to use this action to close a custom wrapper/container, or to insert a tailored advertisement.

## Example:

{% highlight php linenos=table %}
<?php
function maera_loop_wrapper_end() {
    echo '</div><!--close custom container-->';
}
add_action('maera/in_loop/end', 'maera_loop_wrapper_end');
?>
{% endhighlight %}

> **This action is:** *in the loop*.
