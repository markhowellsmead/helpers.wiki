## Suppress `sizes="auto"` in image tags

Since December 2024

    add_filter('wp_img_tag_add_auto_sizes', '__return_false');