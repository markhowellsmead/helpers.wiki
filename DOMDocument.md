## Append HTML string as node to existing document

```php
<?php

namespace SayHello\Theme\Package;

use DOMDocument as GlobalDOMDocument;
use DOMNode;

/**
 * DomDocument stuff
 *
 * @author Say Hello GmbH <hello@sayhello.ch>
 */
class DomDocument
{
	/**
	 * Helper function to allow easy adding an
	 * HTML string to the parent as a child node.
	 *
	 * @param DOMNode $parent
	 * @param string $source
	 * @return void
	 */
	public function appendHTML(DOMNode $parent, string $html)
	{
		$tmpDoc = new GlobalDOMDocument();
		$tmpDoc->loadHTML(mb_convert_encoding($html, 'HTML-ENTITIES', 'UTF-8'));
		foreach ($tmpDoc->getElementsByTagName('body')->item(0)->childNodes as $node) {
			$node = $parent->ownerDocument->importNode($node, true);
			$parent->appendChild($node);
		}
	}
}
```