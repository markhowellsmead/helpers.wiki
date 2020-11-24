`InnerBlocks`refers to a technology used in the [[WordPress]] [[Gutenberg]] (Block) Editor.

## Example of React version

````jsx
<InnerBlocks
	allowedBlocks={(['core/heading'], ['core/paragraph'], ['core/buttons'])}
	templateLock={true}
	template={[
		[
			'core/heading',
			{
				align: 'right',
				level: 2,
				content: 'Lorem ipsum'
			}
		],
		['core/paragraph', {
			align: 'right',
			content: '<strong>Lorem ipsum dolor sit amet, consectetur adipisicing elit</strong>'
		}],
		['core/paragraph', {
			align: 'right',
			content: 'Lorem ipsum dolor sit amet, consectetur adipisicing elit , sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.'
		}],
		['core/buttons', {
			align: 'right'
		}, [
			['core/button', {
				borderRadius: 0,
				text: 'Button-Text',
				url: '#'
			}]
		]
		],
	]}
/>
````