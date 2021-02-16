As of version 2.0.0 of the [Mark Posts Plugin](https://wordpress.org/plugins/mark-posts/), we've implemented the filter `mark_posts_taxonomy_args` to overwrite the arguments (see [`$args`](https://developer.wordpress.org/reference/functions/register_taxonomy/#parameters)) of the registered marker taxonomy.

## Usage
As of version 2.0.0 of the plugin, marker taxonomy terms are no longer public by default.
To restore the behaviour of version 1.x of the plugin, set `public` to `true`:

```php
add_filter( 'mark_posts_taxonomy_args', 'set_custom_marker_taxonomy_args' );
function set_custom_marker_taxonomy_args( $args ) {
  $args['public'] = true;  
  return $args;
}
```

The filter above will make the marker taxonomy terms visible (public) in the front-end of the theme. This is the default behaviour for version 1.x of the plugin.