[Block Patterns](https://developer.wordpress.org/block-editor/reference-guides/block-api/block-patterns/) in WordPress are collections which provide an author with a pre-defined set of blocks, with which content can be more quickly created. After inserting a Block Pattern, the editor can then edit the content as required. Whereas Reusable Blocks are kept in sync. everywhere they are used, Block Patterns are not kept in sync. if they are edited. (The original basis in the theme or plugin code always remains the same.)

## Use with [Hello Roots](https://github.com/SayHelloGmbH/hello-roots/)

### Register the block pattern using PHP.

(_src/Pattern/EventGroup.php_)

```php
<?php

namespace SayHello\Theme\Pattern;

/**
 * Register single block pattern
 *
 * @author Mark Howells-Mead <mark@sayhello.ch>
 */
class EventGroup
{

	public function run()
	{
		add_filter('init', [$this, 'register'], 1, 1);
	}

	public function register()
	{
		ob_start();
		get_template_part('partials/patterns/event-group');
		$content = ob_get_contents();
		ob_end_clean();

		register_block_pattern(
			'sht/event-group',
			[
				'title' => __('Group with events', 'sha'),
				'categories' => ['boxes'],
				'blockTypes' => ['core/template-part/uncategorized'],
				'content' => $content,
			]
		);
	}
}
```

### Providing the content for the block pattern

(_partials/patterns/event-group.php_)

```php
<!-- wp:group {"backgroundColor":"secondary"} -->
<div class="wp-block-group has-secondary-background-color has-background">
	<!-- wp:paragraph -->
	<p><strong><?php _ex('1. Januar 2050', 'Example content for block pattern', 'sht'); ?>:</strong><br><?php _ex('Lorem Ipsum dolor sit amet.', 'Example content for block pattern', 'sht'); ?><br><a href="#"><?php _ex('Mehr erfahren', 'Example content for block pattern', 'sht'); ?></a></p>
	<!-- /wp:paragraph -->

	<!-- wp:paragraph -->
	<p><strong><?php _ex('2. Januar 2050', 'Example content for block pattern', 'sht'); ?>:</strong><br><?php _ex('Lorem Ipsum dolor sit amet.', 'Example content for block pattern', 'sht'); ?><br><a href="#"><?php _ex('Mehr erfahren', 'Example content for block pattern', 'sht'); ?></a></p>
	<!-- /wp:paragraph -->

	<!-- wp:paragraph -->
	<p><strong><?php _ex('3. Januar 2050', 'Example content for block pattern', 'sht'); ?>:</strong><br><?php _ex('Lorem Ipsum dolor sit amet.', 'Example content for block pattern', 'sht'); ?><br><a href="#"><?php _ex('Mehr erfahren', 'Example content for block pattern', 'sht'); ?></a></p>
	<!-- /wp:paragraph -->
</div>
<!-- /wp:group -->
```