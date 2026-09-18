## Docs, posts and reference

* https://github.com/WordPress/gutenberg/tree/master/docs/designers-developers/developers
* [Block Styles in Gutenberg](https://www.billerickson.net/block-styles-in-gutenberg/)
* [Learning Gutenberg: Setting up a Custom webpack Config](https://css-tricks.com/learning-gutenberg-6-setting-up-a-custom-webpack-config/)
* [Building a block with Advanced Custom Fields](https://www.billerickson.net/building-gutenberg-block-acf/)
* [How to extend existing Gutenberg blocks in WordPress](https://www.liip.ch/en/blog/how-to-extend-existing-gutenberg-blocks-in-wordpress)
* [Managing WordPress Metadata in Gutenberg Using a Sidebar Plugin](https://css-tricks.com/managing-wordpress-metadata-in-gutenberg-using-a-sidebar-plugin/)
* [WordPress (React) Storybook](https://wp-storybook.netlify.app/)
* [Stackable live demo](https://demo.wpstackable.com/blog-posts/)
* [Stackable source code](https://github.com/gambitph/Stackable)
* [Core Blocks](https://github.com/WordPress/gutenberg/tree/master/packages/block-library/src)
* [Core playground](https://wordpress.github.io/gutenberg/)
* [Add Polylang support to WordPress Customizer](https://gist.github.com/markhowellsmead/7e3c298cfefc2f0572a7f2eb6afb5f43)

## Blocks

## Errors

### Minified React error #321

_23.5.2022_: this error was caused when trying to use a component using `withSelect` from within the save function of a custom block. It's not possible to use async calls within the save function; the HTML generated here has to be generated synchronously.

## Code examples

* [Blocks](https://github.com/markhowellsmead/helpers/blob/master/wordpress/Gutenberg/Blocks/) (mhm)
* [Blocks by Say Hello](https://github.com/SayHelloGmbH/Gutenberg/tree/master/blocks)
* [Block Transforms](https://github.com/markhowellsmead/helpers/blob/master/wordpress/Gutenberg/Block%20Transforms/transforms.js)

### Starting point for development

* https://gist.github.com/markhowellsmead/be262723642b7bb57ee09d219fc086ae

## List all available blocks

Run `wp.blocks.getBlockTypes().forEach(function (data) {console.log(data.name);});` in the browser console when the editor is open.

## Monitor changes to categories

[[Gutenberg-Taxonomies|Gutenberg taxonomies]]

### List all blocks in the current page

Run `wp.data.select('core/editor').getBlocks()` in the browser console when the editor is open.

### Get a single block.

Run `wp.data.select('core/block-editor').getBlock('d8cbffe7-d7f1-48cf-ba30-fea9426e2903')` (where d8cbffe7-d7f1-48cf-ba30-fea9426e2903 is the block ID) in the browser console when the editor is open.

### Alignment

To force a block to only be available with *full* or *wide* alignment…

* don't add any `align` options to the block component configuration
* add the appropriate CSS class to the block wrapper's HTML
* dynamically apply the appropriate `data-align` attribute in the `componentDidMount` class function.

```jsx
const {Component} = wp.element;

…

edit: class extends Component {
	constructor(props) {
		super(...arguments);
		this.props = props;
	}

	componentDidMount(){
		document.querySelector('#block-' + this.props.clientId).setAttribute('data-align', 'wide');
	}

	render() {
		return …
…
```

#### Custom alignments
```jsx
wp.hooks.addFilter(
    'blocks.registerBlockType',
    'my-theme/namespace',
    function( settings, name ) {
        if ( name === 'core/paragraph' ) {
            return lodash.assign( {}, settings, {
                supports: lodash.assign( {}, settings.supports, {
                    align: ['medium','wide','full'],
                } ),
            } );
        }
        return settings;
    }
);
```

### Alignment in server-side rendered blocks

```php
<?php

register_block_type('shb/demo', [
    'attributes' => [
        'align' => [
            'type' => 'string',
            'enum' => ['wide', 'full'],
        ]
    ],

  …

if (!empty($align = $attributes['align'] ?? '')) {
    $align = "align{$align}";
    }

<div <?php echo get_block_wrapper_attributes(['class' => $align]); ?>>

…
```

### Attributes

#### InnerBlocks

##### Copy manually-built group

* https://gutenberghub.com/copy-block-template-code/

##### Attributes

Get all attributes of the specified `innerBlocks` object.

```jsx
wp.data.select('core/block-editor').getBlock('87711d0c-b1f5-4609-bbb0-f3a78b275620').innerBlocks
```

#### onChange

##### Update title when alignment changes

```jsx
componentDidUpdate(prevProps){
	if(prevProps.attributes.align !== this.props.attributes.align){
		// do something
		// this.props.setAttributes({title: `RE-ALIGNED: ${this.props.attributes.align}`});
	}
}
```

#### style

Get the block's selected style in the `save` function.

```jsx
const { className } = props.attributes;
const isStyle = RegExp(/is-style-/);
const styleName = isStyle.test(className) ? className.replace(isStyle, '') : null;
```

##### Use different LazySizes image when alignment changes

```jsx
componentDidUpdate(prevProps){
	if(prevProps.attributes.align !== this.props.attributes.align){
		// You have to use a local variable here. Using this.props.attributes.imagesize
		// to determine the imagesize doesn't work
		let imagesize = this.props.attributes.align === 'wide' ? 'panorama' : 'full';
		this.props.setAttributes({imagesize: imagesize});
		getLazySrcs(this.props.attributes.image.id, imagesize).then(image => this.props.setAttributes({image}));
	}
}
```

### Core

* https://gist.github.com/markhowellsmead/37804b1c67cd727c8413a9aa3adc053f

### Third-party

* [Post Selector](https://github.com/vermiliondesign/gutenberg-post-selector) (Search and select)

### Own (work)

#### Blocks

* [Post Selector](https://gist.github.com/markhowellsmead/dbe656a41f3846a08956cc6514626467) (Single-select dropdown of all (custom) posts, ordered by title.

#### Components

* [BackgroundImageElement](https://gist.github.com/markhowellsmead/55a6eb51d645d2164e8f2212e6d3866c)
* [MediaUpload Component](https://gist.github.com/markhowellsmead/599688972d4bcd9cfd7ba35744d717b1)
* [LazyImage Component](https://gitlab.com/magma-branding/sht-magmabranding/blob/master/.build/assets/gutenberg/vendor/LazyImage.jsx)

### ServerSideRender

* [LazyImage handling backend/frontend](https://gist.github.com/markhowellsmead/588ed9f838a89e75526e45c420055fc8)

## Content

* [Dummy content for Gutenberg Theme development](https://gist.github.com/markhowellsmead/5e41a555e42e96631dd6b646443f34c6)

## Editor

* [Add post type and post slug class name in Editor](https://gist.github.com/markhowellsmead/e8f24623bfe6592469e982aed7ac6594) (for custom editor styling by post type and/or slug)
* [Customize Block Styles](https://www.billerickson.net/block-styles-in-gutenberg/)
* [Enqueue Block Editor Assets (Plugin)](https://gist.github.com/markhowellsmead/9493ce3f55b5f38c7269ec6cae2f823b)
* [Implement Block Styles](https://code.tutsplus.com/tutorials/implementing-block-style-variations-in-gutenberg-part-1--cms-32243)

## Example code

* [Hello Gutenberg](https://github.com/SayHelloGmbH/hello-gutenberg) by [Say Hello](https://sayhello.ch/)
* [How to build a Block WordPress Plugin](https://github.com/zgordon/how-to-gutenberg-plugin) (Zac Gordon)
* [Post List Block](https://github.com/bigbite/gutenberg-postlist-demo)
* [How to make an editable WordPress Gutenberg block with Inspector Controls on the sidebar](https://medium.com/@eudestwt/how-to-make-an-editable-wordpress-gutenberg-block-with-inspector-controls-on-the-sidebar-8779f4eddf8e) (May 2018)

## Patterns

Patterns are groups of Blocks, which can be inserted by an author in one action (e.g. clicking on a button or preview image). [[Gutenberg Patterns]]

## Templates

* [Register a Gutenberg Template](https://wordpress.org/gutenberg/handbook/designers-developers/developers/block-api/block-templates/), which contains a pre-defined set of other Blocks. e.g. if the user often creates the same content for a specific type of Post.

## Translation

JavaScript translations are read in from enqueued scripts, not from source files. Because the built scripts are JS and minified by Webpack, the regular `__` and `_x` function names are replaced.

### Exclusions

Create the POT file with relevant exclusions via the command line. Only the generated client-facing JavaScript files in e.g. _assets/dist_ should be scanned.

```bash
wp i18n make-pot . languages/shp_flatcare_redirect.pot --exclude="assets/src,assets/gulp,gulpfile.babel.js"
```

### Load script translations from JSON

Example for a simple plugin implementation, April 2024. The priority 100 appears to be essential for scripts loaded in the editor using block.json.

```php
// Load editor (JS) translations
// Caution, different path definition than for the frontend
function shp_block_editor_set_script_translations()
{
	$script_handle = generate_block_asset_handle('shp/my-block', 'editorScript');
	wp_set_script_translations($script_handle, 'shp_my_block', plugin_dir_path(__FILE__) . 'languages');
}
add_action('enqueue_block_assets', 'shp_block_editor_set_script_translations', 100);
```

### Notes and references

* [Core ref.](https://developer.wordpress.org/block-editor/developers/internationalization/)
* The enqueued source file path is used in order to generate an MD5 hash within the file name. (e.g. _assets/dist/blocks/blocks.js_. WordPress core always uses the unminified path.) If the file is created correctly, check the MD5 hash and the path being used. A double-slash in the path will cause the wrong MD5 path to be used.
* Make sure `wp-i18n` is a dependency of your Gutenberg script.
* Call `wp_set_script_translations` on the `enqueue_block_assets` hook. (This is already in [my base Theme](https://github.com/SayHelloGmbH/hello-fse/blob/main/src/Package/BlockEditor.php#L153).)
* Make a new POT file using `wp i18n make-pot . languages/sht.pot` in the Theme directory.
* Make a new PO file using `cp sht.pot sht-fr_FR.po`.
* Call `wp i18n make-json sht-fr_FR.po --no-purge` in the _languages_ folder to parse the PO file.

### Error with `wp i18n make-pot`

_ "Uncaught Error: Maximum function nesting level of '256' reached, aborting"_

Solution: If using Local By Flywheel (with xdebug), increase `xdebug.max_nesting_level` to 512 or 1024. Change this in e.g. _conf/php/php.ini.hbs_ and then restart the server.

### Articles

* [Internationalization in WordPress 5.0](https://pascalbirchler.com/internationalization-in-wordpress-5-0/) (Pascal Birchler)

## Tutorials

* [Learning Gutenberg - Custom Card Block](https://css-tricks.com/learning-gutenberg-7-building-our-block-custom-card-block/) (CSS Tricks)
* [Creating an advanced block for Gutenberg](https://bigbite.net/creating-advanced-block-gutenberg/) (with `PostSelector` and `PostList` components)

## Widgets

* [Block to insert Widget Area](https://github.com/humanmade/gutenberg-widgets)

## HTML filter rendered block
```php
add_filter('render_block', function ($block_content, $block) {
	// Target core/* and core-embed/* blocks.
	if (preg_match('~^core/|core-embed/~', $block['blockName'])) {
		$block_content = sprintf('<div class="some__class">%s</div>', $block_content);
	}
	return $block_content;
}, PHP_INT_MAX - 1, 2);
```

## Get options and ACF options via REST API in the Editor

To get the WordPress Options from within the Editor (e.g. for use in a Block), use the following.

```javascript
import api from '@wordpress/api';

…

api.loadPromise.then(() => {
    settings = new api.models.Settings();
    settings.fetch().then(response => {
        console.log(response);
    });
});
```

To add a custom field to the REST response, use the `register_setting` function. The option key 
is usually e.g. `sht_myfield` but must be prefixed if the field is registered using ACF's 
`acf_add_local_field_group` function.

```php
add_action('init', [$this, 'registerPublicOptions']);

public function registerPublicOptions()
{
    // Field registered using WP
    register_setting('options', 'sht_my_acf_field', [
        'type' => 'string',
        'sanitize_callback' => 'sanitize_text_field',
        'show_in_rest' => true,
        'default' => ''
    ]);

    // Field registered using ACF
    register_setting('options', 'options_sht_my_acf_field', [
        'type' => 'string',
        'sanitize_callback' => 'sanitize_text_field',
        'show_in_rest' => true,
        'default' => ''
    ]);
}
```

## Disable full screen editing mode
```javascript
if (wp.data) {
	wp.data.select( "core/edit-post" ).isFeatureActive( "fullscreenMode" ) && wp.data.dispatch( "core/edit-post" ).toggleFeature( "fullscreenMode" );
}
```

## Transforms

* [Transform core list block to custom block with multiple InnerBlocks](https://gist.github.com/markhowellsmead/a01e30e3589b5be0c4886a3f2c207a76)

## Subscribing to changes in the block editor

e.g. if you want to show a list of all the headings in the block editor within a custom Table of Contents block.

```javascript
import { _x } from '@wordpress/i18n';
import { useBlockProps } from '@wordpress/block-editor';
import { getBlockDefaultClassName, registerBlockType } from '@wordpress/blocks';
import { Disabled } from '@wordpress/components';
import { select, subscribe } from '@wordpress/data';
import { useState } from '@wordpress/element';

import block_json from '../../../../block.json';
const { name: block_name } = block_json;
const classNameBase = getBlockDefaultClassName(block_name);

registerBlockType(block_name, {
	edit: () => {
		const blockProps = useBlockProps();
		const [headings, setHeadings] = useState([]);

		// Watch for changes to the block list and update the headings list
		subscribe(() => {
			const selected_blocks = select('core/block-editor')
				.getBlocks()
				.filter(function (block) {
					return block.name === 'core/heading';
				});

			setHeadings(selected_blocks);
		});

		// Create the list of headings from the list of blocks
		const headingsList = headings.map((heading, index) => (
			<li key={index} className={`${classNameBase}__entry`}>
				<a dangerouslySetInnerHTML={{ __html: heading.attributes.content }} />
			</li>
		));

		return (
			<div {...blockProps}>
				<Disabled>
					<ul className={`${classNameBase}__entries`}>{headingsList}</ul>
				</Disabled>
			</div>
		);
	},
});
```

## Get the current post language in the Block Editor

    import { select } from '@wordpress/data';

    export const getCurrentPostLanguage = () => {
        return new Promise(resolve => {
            let postLanguage;

            const postId = select('core/editor').getCurrentPostId(),
                postType = select('core/editor').getCurrentPostType();

            if (postId && postType) {
                postLanguage = select('core').getEntityRecord('postType', postType, postId)?.lang || 'de';
            }

            resolve(postLanguage || 'de');
        });
    };


## Remove “Edit Website” link from admin bar

The link to "Edit Website” can be confusing for users. This will remove it according to user role; in this example, if the user is in a multisite environment but not a super user.

```php
add_action('admin_bar_menu', [$this, 'adminBar'], 999); // Priority is important
…
/**
 * Filter the admin bar.
 *
 * @param WP_Admin_Bar $wp_admin_bar Passed by reference.
 * @return void
 */
public function adminBar(WP_Admin_Bar $wp_admin_bar): void
{
	if (is_multisite() && !is_super_admin()) {
		$wp_admin_bar->remove_node('site-editor');
	}
}
```