In [[WordPress]], [[Gutenberg]] Patterns are pre-defined collections of Blocks which can be inserted into the Block Editor using a single action by an author. For example, clicking a button or preview image.

## Example code

### Insert HTML markup

#### Sample HTML

* A grouped four-column navigation using nothing but core Blocks. https://gist.github.com/markhowellsmead/3c75d5342a5f96fe799f205d93674d68

```javascript
let htmlMarkup = '<h2>My Headline</h2><ul><li>Item 1</li><li>Item 2</li></ul>';
let newBlocks = wp.blocks.rawHandler({HTML: htmlMarkup});
wp.data.dispatch('core/editor').insertBlocks(newBlocks);
```