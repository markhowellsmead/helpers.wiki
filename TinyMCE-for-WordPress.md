The WordPress admin area uses [Tiny MCE](https://www.tinymce.com/) for the RTE editors. To add a button of your own, take the following steps. (Example is for adding the functionality in a plugin; example files are [here](https://github.com/mhmli/helpers/tree/master/wordpress/TinyMCE).)

* Add the functionality via *[Classes/TinyMCE.php](https://github.com/mhmli/helpers/blob/master/wordpress/TinyMCE/TinyMCE.php)*. You'll need to customize this file so that it references your own plugin: from the namespace to the plugin key and any translations.
* Include the file to the plugin's main `__construct` function. Wrap it in `if(is_admin()){…}` so that it doesn't get called unnecessarily in the frontend.
* Then initialize the object immediately in the plugin `__construct` function using `new TinyMCE();`.

The class adds the following files:

* *mce_buttons.css* contains the CSS styling rules for the button. Preferably use the [Dashicons](https://developer.wordpress.org/resource/dashicons/) font. (Full icon documentation [here](http://archive.tinymce.com/wiki.php/API3:method.tinymce.Editor.addButton).)
* *mce_buttons.js* creates and adds the button to the toolbar, including the click handler function.

## Den WordPress-Editor um einen eigenen Button erweitern
* https://krautpress.de/2017/editor-um-button-erweitern/