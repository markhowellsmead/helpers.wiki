## Select all descendants of a parent by attribute

```php
$elements = $xpath->query('//table[contains(@class, "shop_table")]//td[@data-title]');
```