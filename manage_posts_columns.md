```php

add_filter("manage_{$this->post_type}_posts_columns", [$this, 'adminColumns']);

…

/**
 * Add custom admin columns
 *
 * @param array $columns
 * @return array
 */
public function adminColumns($columns)
{

	$columns = array_merge(
		array_slice($columns, 0, 2, true),
		['message' => _x('Message', 'Admin column title', 'shp_wc_order_sms')],
		['order_id' => _x('Order ID', 'Admin column title', 'shp_wc_order_sms')],
		['sent_time' => _x('Last sent', 'Admin column title', 'shp_wc_order_sms')],
		array_slice($columns, 2, null, true)
	);
	return $columns;
}
```