### maera/admin/options

This filter will add items to the Admin Theme Options page.

You may want to use this filter to add aditional options. However, theme specific customization options should use the customizer and not the options page.

### maera_breadcrumb_trail
### maera_breadcrumb_trail_args
### maera_breadcrumb_trail_items
### maera_breadcrumb_trail_get_bbpress_items
### maera/compiler

This filter will add custom LESS and SASS to the compiler (depending on which one your shell is using - if it's using any).

You may want to use this filter to define your own LESS variables, and add them to the compiler so your styles are compiled with the main stylesheet.

### maera/container_class

This filter will change or add the class to the main container.
You may want to use this filter to change the width of the container or to append a certain CSS class.

Example:

```php
<?php
function maera_container_class() {

    $class_setting = get_theme_mod( 'my_theme_mod',1 );

    if ( $class_setting  == 1){
        $main_class = 'container'; // Bootstrap responsive fixed container class.
    } else {
        $main_class = 'container-fluid'; // Bootstrap fluid full-width container class.
    }

    return $main_class;

}
add_filter( 'maera/container_class', 'maera_container_class' );
?>
```


### maera/content_width
### maera/image/display
### maera/image/height
### maera/image/width
### maera/section_class/primary
### maera/section_class/secondary
### maera/section_class/wrapper
### maera/shells/available
### maera/sidebar/footer
### maera/sidebar/primary
### maera/sidebar/secondary
### maera/styles
### maera/styles/caching
### maera/stylesheet/url
### maera/stylesheet/ver
### maera/timber/cache
### maera/title
### maera/widgets/class
### maera/widgets/title/after
### maera/widgets/title/before