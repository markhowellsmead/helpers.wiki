```php
/**
 * Plugin equivalent of get_template_part()
 *
 * @param string $file_path
 * @param array|mixed ...$attrs	Variable name follows the convention of core.
 * @return void
 */
public function getTemplatePart(string $file_path, ...$attrs)
{

	if (false === strpos($file_path, '.php')) {
		$file_path .= '.php';
	}

	$plugin = shp_must_use();
	$template = "{$plugin->path}/{$file_path}";

	if (file_exists($template)) {
		include $template;
	} else {
		error_log("shp_must_use: Template {$template} not found.");
	}
}
```

To then get the variables which you've passed into the file through the third parameter `$vars`, use `extract($args);` in the included file.