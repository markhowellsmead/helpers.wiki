## Modifying the content of a paragraph

### Block metadata
```html
<!-- wp:paragraph {
            "metadata":{
                "bindings":{
                    "content":{
                        "source":"shp2024/current-date"
                    }
                }
            }
        } -->
    <p>CURRENT DATE</p>
<!-- /wp:paragraph -->
```

## Modifying the URL of a button block
```html
<!-- wp:buttons -->
    <div class="wp-block-buttons">
        <!-- wp:button {
            "metadata":{
                "bindings":{
                    "url":{
                        "source":"shp2024/post-type-archive-link"
                    }
                }
            }
        } -->
        <div class="wp-block-button"><a class="wp-block-button__link wp-element-button" href="#">zurück</a></div>
        <!-- /wp:button -->
    </div>
<!-- /wp:buttons -->
```

## The PHP
```php
<?php

namespace SayHello\MustUsePlugin\Controller;

class BlockBindings
{
	public function run()
	{
		add_action('init', [$this, 'offerListViewLink']);
	}

	public function offerListViewLink()
	{
		register_block_bindings_source('shpedorex2024/post-type-archive-link', array(
			'label' => __('Post Type Link', 'shp-edorex-2024'),
			'get_value_callback' => [$this, 'offerListViewLinkData'],
		));
	}

	public function offerListViewLinkData($source_args, $block, $attribute_name)
	{

		$post_type = get_post_type();
		$post_type_link = get_post_type_archive_link($post_type);

		if (empty($post_type) || empty($post_type_link)) {
			return null;
		}

		return $post_type_link;
	}
}
```