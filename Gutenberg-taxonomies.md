## Monitoring changes to taxonomy fields

For example, outputting the current category name in a block. Because the 
category name can change independently from the block, we have to render 
it dynamically in PHP using a `ServerSideRender` component. In order to 
reload the preview of the block in the editor, we need to trigger a refresh 
of the block when the user clicks a category on/off, but hasn't saved the 
post. Do this by using a Higher Order Component (HOC) wrapped around the 
`Edit` class.

* [HOC to monitor categories](https://github.com/markhowellsmead/helpers/blob/master/wordpress/Gutenberg/HOC/monitor-categories.jsx)

```JSX
import { withSelect } from '@wordpress/data';
…
export default withSelect( ( select ) => {
	return {
		post_categories: select( 'core/editor' ).getEditedPostAttribute( 'categories' )
	};
} )( Edit );

```

1. Render the HTML of the block on the server based on the current view scope. If the view is being rendered from the editor, use 