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

## Usage of `shp_must_use`

This returns an instance of the plugin controller, so that we don't keep recreating it. Because the Plugin base is namespaced, place the function definition in _inc/functions.php_…

```php
<?php

/**
 * These functions are required in the global namespace
 */

use SayHello\MustUsePlugin\Plugin as PluginClass;

if (!function_exists('shp_must_use')) {
	function shp_must_use(string $file = '')
	{
		return PluginClass::getInstance($file);
	}
}
```

…and then call it in the main plugin file _shp_must_use.php_.

```php
// then call
shp_must_use(__FILE__);
```