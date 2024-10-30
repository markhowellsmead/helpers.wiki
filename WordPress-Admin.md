Functions and reference for the WordPress Admin area.

## Various

* [Add a new "patterns” link in WordPress admin](https://github.com/markhowellsmead/helpers/blob/master/wordpress/Adminbereich/AddPatternsLink.php)

## CSS missing in WordPress Admin

Currently relevant after updating to WordPress 6.3. Flushes all Core CSS files which are cached as transients.

**Don't forget to add the ` --network` flag in a multisite installation.**

```bash
wp transient delete wp_core_block_css_files
```

## Custom filtering

* [Custom taxonomy filter](https://gist.github.com/markhowellsmead/6d1653ca14fc77dd1b59aa8cd3c8af00)
* [Filter admin results by custom meta date field value](https://gist.github.com/markhowellsmead/7dd9c1b746cf0a99babe3bed8c969c73)

## Add content box to Tools overview

```php
add_action('tool_box', [$this, 'renderToolBox']);

…

public function renderToolBox()
{
?>
	<div class="card">
		<h2 class="title"><?php esc_html_e('IDX Output for Property Owner', 'shp-propertyowner-idx'); ?></h2>
		<p>
			<?php
			esc_html_e(
				'The plugin is active and allows you to export data in IDX format.',
				'shp-propertyowner-idx'
			)
			?>
		</p>
		<p>
			<a href="<?php echo admin_url('tools.php?page=shp-propertyowner-idx'); ?>">
				<?php esc_html_e('View options', 'shp-propertyowner-idx'); ?>
			</a>
		</p>
	</div>
<?php
}

```