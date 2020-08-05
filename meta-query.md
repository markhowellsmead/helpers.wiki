See also [[tax_query]].

Make sure that the array is two levels deep.

## Get posts by meta key
```php
'meta_query' => [
	[
		'key' => 'sht_related_teammember',
		'value' => $teammember_id,
		'compare' => '=' // optional if 'equals'
	]
],
```