## What does this action do?

This action will trigger before the header begins to load.

## Why do I want to use it?

You may want to use this action to load additional scripts.

## Example:

{% highlight php linenos=table %}
<?php
function maera_header_scripts() {
    wp_register_script( 'my_script', get_template_directory_uri() . '/my-shell/assets/js/myscript.js', false, null, true );
    wp_enqueue_script( 'my_script' );
}
add_action('maera/header/before', 'maera_header_scripts');
?>
{% endhighlight %}

> **This action is:** *out of the loop*.
