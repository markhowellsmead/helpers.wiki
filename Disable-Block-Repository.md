```php
add_action('admin_init', [$this, 'disableBlockDirectory']);

…

/**
 * Disable the remote block directory.
 *
 * @return void
 */
public function disableBlockDirectory(): void
{
	remove_action('enqueue_block_editor_assets', 'wp_enqueue_editor_block_directory_assets');
}
````