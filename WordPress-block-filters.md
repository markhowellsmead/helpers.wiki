## Add preset image size selector to post featured image block

* https://gist.github.com/markhowellsmead/1cfebd6c93ae2acf7c98261115f6133f

## Save the heading block's clientId as a block attribute

```javascript
import { __ } from '@wordpress/i18n';
import { addFilter } from '@wordpress/hooks';
import { createHigherOrderComponent } from '@wordpress/compose';

const allowedBlocks = ['core/heading'];

addFilter('blocks.registerBlockType', 'shp/core-heading/block-attributes', settings => {
    if (!allowedBlocks.includes(settings.name)) {
        return settings;
    }

    return {
        ...settings,
        attributes: {
            ...settings.attributes,
            clientId: {
                type: 'string',
                default: '',
            },
        },
    };
});

addFilter(
    'editor.BlockEdit',
    'sht/core-heading/block-attributes',
    createHigherOrderComponent(BlockEdit => {
        return props => {
            const { attributes, name, clientId, setAttributes } = props;

            if (!allowedBlocks.includes(name)) {
                return <BlockEdit {...props} />;
            }

            setAttributes({
                ...attributes,
                clientId,
            });

            return <BlockEdit {...props} />;
        };
    })
);
```