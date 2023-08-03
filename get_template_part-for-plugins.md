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

    $path = "{$path}/src/Blocks/OrderEdit/partials/{$name}.php";

    // https://developer.wordpress.org/reference/functions/load_template/
    load_template($path, false, $vars);
}
```