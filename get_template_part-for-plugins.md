```php
/**
 * Plugin equivalent of get_template_part()
 * Usage: $class_object->getPluginPartial(
 *
 * @param string $name
 * @param array $vars
 * @return void
 */
public function getPluginPartial(string $name, array $vars, $path = ''): void
{

    if(empty($path)){
        $path = shp_plugin_get_instance()->dir.'/partials';
    }

    $path = "{$path}/{$name}.php";

    // https://developer.wordpress.org/reference/functions/load_template/
    load_template($path, false, $vars);
}
```

To then get the variables which you've passed into the file through the third parameter `$vars`, use `extract($args);` in the included file.