WordPress core contains an [backbone API client](https://developer.wordpress.org/rest-api/using-the-rest-api/backbone-javascript-client/) which can be used in our JavaScript files to get e.g. the root URL or the current `nonce` value, or to carry otu more complex actions. In order to use it, add _wp-api_ as a dependency to your JavaScript file when enqueueing it.

```php
wp_enqueue_script('shp_my_plugin_ui', shp_my_plugin_get_instance()->url . $loader_script, ['wp-api'], filemtime(shp_my_plugin_get_instance()->path . $loader_script), true);
```