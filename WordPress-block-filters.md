## Code examples

* [Reverse column direction in mobile](https://github.com/markhowellsmead/helpers/tree/master/wordpress/Block%20Editor/blockfilter/Reverse%20column%20direction%20in%20mobile)
* [Add preset image size selector to post featured image block](https://gist.github.com/markhowellsmead/1cfebd6c93ae2acf7c98261115f6133f)

## Save the heading block's clientId as a block attribute

```javascript
/**
 * Save the clientId and anchor attribute to the block attributes
 * This is so that we can use these values in the frontend when
 * parsing the blocks using parse_blocks.
 *
 * (The value of "anchor" is not saved to the database, so we're
 * saving it as an additional custom attribute.)
 *
 * mark@sayhello.ch April 2024
 */

import { __ } from '@wordpress/i18n';
import { addFilter } from '@wordpress/hooks';
import { createHigherOrderComponent } from '@wordpress/compose';

const allowedBlocks = ['core/heading'];

addFilter('blocks.registerBlockType', 'shp/core-heading/block-attributes', (settings) => {
	if (!allowedBlocks.includes(settings.name)) {
		return settings;
	}

	return {
		...settings,
		attributes: {
			...settings.attributes,
			anchorBackup: {
				type: 'string',
				default: '',
			},
			clientId: {
				type: 'string',
				default: '',
			},
		},
	};
});

addFilter(
	'editor.BlockEdit',
	'shp/core-heading/block-attributes',
	createHigherOrderComponent((BlockEdit) => {
		return (props) => {
			const { attributes, name, clientId, setAttributes } = props;
			const { anchor } = attributes;

			if (!allowedBlocks.includes(name)) {
				return <BlockEdit {...props} />;
			}

			setAttributes({
				...attributes,
				clientId,
				anchorBackup: anchor,
			});

			return <BlockEdit {...props} />;
		};
	})
);

```