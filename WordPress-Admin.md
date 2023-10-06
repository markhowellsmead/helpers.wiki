Functions and reference for the WordPress Admin area.

## CSS missing in WordPress Admin

Currently relevant after updating to WordPress 6.3. Flushes all Core CSS files which are cached as transients.

**Don't forget to add the ` --network` flag in a multisite installation.**

```bash
wp transient delete wp_core_block_css_files
```

## Custom filtering

* [Custom taxonomy filter](https://gist.github.com/markhowellsmead/6d1653ca14fc77dd1b59aa8cd3c8af00)
* [Filter admin results by custom meta date field value](https://gist.github.com/markhowellsmead/7dd9c1b746cf0a99babe3bed8c969c73)