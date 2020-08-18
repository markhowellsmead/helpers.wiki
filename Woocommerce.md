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

### Loop through items in order
```php
/ Getting an instance of the WC_Order object from a defined ORDER ID
$order = wc_get_order( $order_id ); 

// Iterating through each "line" items in the order
foreach ($order->get_items() as $item_id => $item_data) {

    // Get an instance of corresponding the WC_Product object
    $product        = $item_data->get_product();

    $active_price   = $item_data->get_price(); // The product active raw price

    $regular_price  = $item_data->get_sale_price(); // The product raw sale price

    $sale_price     = $item_data->get_regular_price(); // The product raw regular price

    $product_name   = $item_data->get_name(); // Get the item name (product name)

    $item_quantity  = $item_data->get_quantity(); // Get the item quantity

    $item_subtotal  = $item_data->get_subtotal(); // Get the item line total non discounted

    $item_subto_tax = $item_data->get_subtotal_tax(); // Get the item line total tax non discounted

    $item_total     = $item_data->get_total(); // Get the item line total discounted

    $item_total_tax = $item_data->get_total_tax(); // Get the item line total  tax discounted

    $item_taxes     = $item_data->get_taxes(); // Get the item taxes array

    $item_tax_class = $item_data->get_tax_class(); // Get the item tax class

    $item_tax_status= $item_data->get_tax_status(); // Get the item tax status

    $item_downloads = $item_data->get_item_downloads(); // Get the item downloads

    // Displaying this data (to check)
    echo 'Product name: '.$product_name.' | Quantity: '.$item_quantity.' | Item total: '. number_format( $item_total, 2 );
}
```

## Payment solutions

* http://mamedev.ch/downloads/datatrans-for-woocommerce/ (not yet trialled 27.6.2018)