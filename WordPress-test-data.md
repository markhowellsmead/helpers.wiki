## Full theme unit test data

* https://codex.wordpress.org/Theme_Unit_Test

Run this in the web root. Requires WP CLI.
```
curl -O https://raw.githubusercontent.com/WPTRT/theme-unit-test/master/themeunittestdata.wordpress.xml
wp plugin install wordpress-importer --activate
wp import ./themeunittestdata.wordpress.xml --authors=create
rm themeunittestdata.wordpress.xml
```

## FakerPress

Plugin, with which you can create or delete random test data (including users etc.)

* https://wordpress.org/plugins/fakerpress/

## Single test page for the Gutenberg Editor

* https://gist.github.com/markhowellsmead/c307582c351822ceedd75a1057453464