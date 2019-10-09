[Sublime Text 3](https://www.sublimetext.com/3) is a code editor for OSX, Windows and Ubuntu. This page contains information which I find relevant.

## Packages I use
* [ACF Snippets](https://github.com/iamhexcoder/acf_snippets)
* [Case Conversion](https://packagecontrol.io/packages/Case%20Conversion)
* [Colorsublime Themes](https://colorsublime.github.io/) ([Chrome Dev Tools](https://colorsublime.github.io/themes/Chrome%20DevTools/))
* [CSS Extended Completions](https://packagecontrol.io/packages/CSS%20Extended%20Completions)
* [DocBlockr](https://packagecontrol.io/packages/DocBlockr)
* [Emmet](https://packagecontrol.io/packages/Emmet)
* [Gist](https://packagecontrol.io/packages/Gist)
* [HTML-CSS-JS Prettify](https://packagecontrol.io/packages/HTML-CSS-JS%20Prettify)
* [InsertDate](https://packagecontrol.io/packages/InsertDate)
* [LESS](https://packagecontrol.io/packages/LESS)
* [Minify](https://packagecontrol.io/packages/Minify)
* [Phpcs](https://packagecontrol.io/packages/Phpcs) (PHP Code Sniffer)
* [phpfmt](https://packagecontrol.io/packages/phpfmt) (PHP auto code tidy on save - no config necessary, just install it)
* [SideBarEnhancements](https://packagecontrol.io/packages/SideBarEnhancements)
* [SublimeCodeIntel](https://packagecontrol.io/packages/SublimeCodeIntel)
* [Sublimerge Pro](http://www.sublimerge.com/)
* [WordPress Completions](https://packagecontrol.io/packages/WordPress%20Completions)

## Minify
Make sure that the [NodeJS CLI plugins](https://packagecontrol.io/packages/Minify) are installed globally.

### User preferences
```
{
	"auto_minify_on_save": true,
	"debug_mode": true,
	"open_file": false,
	"allowed_file_types": [
		"js",
		"svg"
	]
}
```

## Search is slow

Use custom _Preferences.sublime-settings_ to exclude big directories. For example:

```
"folder_exclude_patterns": [
  ".svn",
  ".git",
  ".hg",
  "CVS",
  "dist",
  "vendor",
  "node_modules",
  "jspm_packages",
  "bower_components"
]
```

## PHP Code Sniffer

*Also see [[Coding Standards]].*

### Install dependencies globally

```bash
$ composer global require phpunit/phpunit
$ composer global require phpunit/dbunit
$ composer global require phing/phing
$ composer global require phpdocumentor/phpdocumentor
$ composer global require sebastian/phpcpd
$ composer global require phploc/phploc
$ composer global require phpmd/phpmd
$ composer global require squizlabs/php_codesniffer
```

### Add vendor directory to PATH

In order to have our Composer dependencies available in bash, we need to add the composer vendor/bin directory to our PATH.

    echo 'export PATH="$PATH:$HOME/.composer/vendor/bin"' >> ~/.bashrc
    source ~/.bashrc

### Configure Sublime Text

Use Sublime Text's Package Control (_Preferences -> Package Control -> Install Package -> Phpcs_) to install the plugin _Phpcs_.

### Configure Sublime Text Phpcs

* [Dev ruleset (XML)](https://gist.github.com/markhowellsmead/655d16dcd96a088beb838a67fb47d60e)

Save the XML file in e.g. your home folder and then reference it in your PHP Code Sniffer configuration: @Sublime Text -> Preferences -> Package Settings -> PHP Code Sniffer -> Settings - User@. Here you can configure if Phpcs should automatically run on save which ruleset to use etc. 

* [Sublime Text settings](https://gist.github.com/markhowellsmead/275c4a8b041b23ad558bf7e4b698bf04)