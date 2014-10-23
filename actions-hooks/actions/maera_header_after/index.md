## What does this action do?

This action will fire when the header has finished loading.

## Why do I want to use it?

You may want to use this action to insert a secondary menu after the header.

## Example:

{% highlight php linenos=table %}
<?php
function maera_header_menu_after() {
    wp_nav_menu( array('menu' => 'My Menu' ));
}
add_action('maera/header/after', 'maera_header_menu_after');
?>
{% endhighlight %}

> **This action is:** *out of the loop*.
