## Integration to Hello Roots

* `npm i -S mmenu-js`
* Instead of using the relative paths in the custom build example, use the direct path e.g. `@import 'mmenu-js/src/core/oncanvas/mmenu.oncanvas';` which our Webpack config will find automatically.
* [Starting point for JavaScript and SCSS](https://github.com/markhowellsmead/helpers/tree/master/wordpress/JavaScript/mmenu.js)
* The aria-toggler script from Hello Roots will recognise `data-toggle-style="mm-menu_opened"`: add it to the `nav` element with the ID `mobile-menu`.