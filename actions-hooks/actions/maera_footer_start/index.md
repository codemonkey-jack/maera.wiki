## What does this action do?

This action will fire at the very beginning of the footer.

## Why do I want to use it?

You may want to use this action to insert an advertisement, or you can even load scripts at the end of the page.

## Example:

{% highlight php linenos=table %}
<?php
function maera_footer_scripts() {
    wp_register_script( 'my_script', get_template_directory_uri() . '/my-shell/assets/js/myscript.js', false, null, true );
    wp_enqueue_script( 'my_script' );
}
add_action('maera/footer/start', 'maera_footer_scripts');
?>
{% endhighlight %}

> **This action is:** *out of the loop*.
