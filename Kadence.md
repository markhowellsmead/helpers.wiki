## Filter preset fonts sizes

```php
add_filter('kadence_blocks_variable_font_sizes', function ($font_sizes) {
	$font_sizes['sm'] = "10px";
	return $font_sizes;
});
```