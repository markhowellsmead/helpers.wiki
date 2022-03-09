## ServerSideRender with Title

```jsx
import { registerBlockType } from '@wordpress/blocks';
import { InspectorControls, useBlockProps } from '@wordpress/block-editor';
import ServerSideRender from '@wordpress/server-side-render';
import { _x } from '@wordpress/i18n';
import { sayhello as icon } from '../../icons';
import { Fragment } from '@wordpress/element';
import { PanelBody } from '@wordpress/components';

const blockName = 'sht/post-more-same-category';

registerBlockType(blockName, {
    apiVersion: 2,
    title: _x('Weitere Artikel zum gleichen Thema', 'Block title', 'sha'),
    icon,
    category: 'sht/blocks',
    supports: {
        align: false,
        html: false,
    },
    attributes: {
        title: {
            type: 'string',
            default: '',
        },
    },
    edit: ({ attributes }) => {
        const blockProps = useBlockProps();

        const { title } = attributes;

        return (
            <Fragment>
                <InspectorControls>
                    <PanelBody label={__('Einstellungen', 'sha')}>
                        <TextControl
                            label={__('Überschrift', 'sha')}
                            value={title}
                            onChange={title => setAttributes({ title })}
                        />
                    </PanelBody>
                </InspectorControls>
                <div {...blockProps}>
                    <ServerSideRender block={blockName} attributes={attributes} />
                </div>
            </Fragment>
        );
    },
    save() {
        return null;
    },
});

```