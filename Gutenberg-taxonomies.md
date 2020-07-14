## Monitoring changes to taxonomy fields

For example, outputting the current post category name in a block. Because the 
category name can change independently from the block, we have to render 
it dynamically in PHP using a `ServerSideRender` component. 

In order to reload the preview of the block in the editor, we need to trigger 
a refresh of the block when the user clicks a category on/off, but hasn't 
yet saved the post. Do this by using a Higher Order Component (HOC) wrapped 
around the `Edit` class.

* [HOC to monitor categories](https://github.com/markhowellsmead/helpers/blob/master/wordpress/Gutenberg/HOC/monitor-categories.jsx)

1. Use a block attribute of type Array to a) trigger the refresh and b) pass the selected, unsaved categories to the server-side-render function.
2. Render the HTML of the block on the server based on the current view scope. If the view is being rendered from the editor, use the Array attribute.