With [v1.1.0](https://github.com/flymke/mark-posts/releases/tag/v1.1.0) of the [Mark Posts Plugin](https://wordpress.org/plugins/mark-posts/) we've implemented the filter `mark_posts_dashboard_query` to allow custom queries on the dashboard widget.

**Note:** The content of the dashboard widget is cached via the [Transients API](http://codex.wordpress.org/Transients_API)! Make sure to refresh your transients after updating the filter! (This can be done by (re-)saving any post or via a plugin like [Transients Manager](https://wordpress.org/plugins/transients-manager/).)

## Usage
To display only marked posts with a `post_status` of `draft` that are tagged with `upcoming` one can add the following filter to the `functions.php` of the theme:

    add_filter( 'mark_posts_dashboard_query', 'set_custom_dashboard_query' );
    function set_custom_dashboard_query( $args ) {
        $args['post_status'] = array( 'draft' );
        $args['tag'] = 'upcoming';
        return $args;
    }

## Query Parameters
In detail information about the available query parameters can be found at [WP Query](http://codex.wordpress.org/Class_Reference/WP_Query)
