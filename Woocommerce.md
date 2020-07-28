## Disable all but standard products

```
add_filter('product_type_selector', function($product_types) {
    unset($product_types['variable']);
    unset($product_types['grouped']);
    unset($product_types['external']);
    return $product_types;
});
```

## Add a custom options page to the Woocommerce backend

…use `parent_slug => 'woocommerce'`.

## Plugins/extensions

* [Mailchimp for Woocommerce](https://wordpress.org/plugins/mailchimp-for-woocommerce/)
* [Shipping carriers](https://woocommerce.com/product-category/woocommerce-extensions/shipping-methods/shipping-carriers/) (live courier costs)
* [Multi currency](https://woocommerce.com/products/multi-currency/)
* [Woocommerce PDF Invoices and Packing Slips](https://wordpress.org/plugins/woocommerce-pdf-invoices-packing-slips/)

### Rounding to the nearest 5 Rp. (Switzerland)

```php
add_filter('woocommerce_calculated_total', [$this, 'roundPriceForSwitzerland'], 10, 1);
public function roundPriceForSwitzerland($price)
{
	// Rounds total to closest 5 Rp.
	return round(($price + 0.000001) * 20) / 20;
}
```

### Snippets

#### Woocommerce PDF Invoices and Packing Slips

```php
add_filter('wpo_wcpdf_custom_attachment_condition', [$this, 'pdfInvoiceCondition'], 10, 2);

/**
 * Only attach a PDF invoice to the email if the payment type 'invoice' is selected
 * @param  boolean $condition The initial condition state
 * @param  WP_Post $order     The order as a WordPress Post Object
 * @return boolean
 */
public function pdfInvoiceCondition($condition, $order)
{
	if ($condition) {
		$payment_method = get_post_meta($order->id, '_payment_method', true);
		if ($payment_method !== 'invoice') {
			$condition = false;
		}
	}
	return $condition;
}

```

## Payment solutions

* http://mamedev.ch/downloads/datatrans-for-woocommerce/ (not yet trialled 27.6.2018)