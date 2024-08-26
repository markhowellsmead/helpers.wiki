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

## Revising the content of a block's HTML

```php
<?php

namespace PT\MustUse\Blocks\CoreImage;

use DOMDocument;
use DOMXPath;

class Block
{
	public function run()
	{
		add_filter('render_block_core/image', [$this, 'render'], 10, 2);
	}

	public function render($html, $block)
	{
		$className = $block['attrs']['className'] ?? '';

		if (strpos($className, 'is-style-webcam') === false) {
			return $html;
		}

		libxml_use_internal_errors(true);
		$document = new DOMDocument();
		$content = $this->convertStringEncoding($html);
		$document->loadHTML($content);
		$xpath = new DOMXPath($document);
		$nodeList = $xpath->query('//img');

		foreach ($nodeList as $node) {
			$new_src = $node->getAttribute('src') . (parse_url($node->getAttribute('src'), PHP_URL_QUERY) ? '&' : '?') . 'force=' . rand(1, 1000000);
			$node->setAttribute('src', $new_src);
		}

		$body = $document->saveHtml($dom->getElementsByTagName('body')->item(0));
		return str_replace(['<body>', '</body>'], '', $body);
	}

	/**
	 * PHP 8.2-compatible string conversion.
	 * Formerly mb_convert_encoding($string, 'HTML-ENTITIES', 'UTF-8')
	 *
	 * @param string $string
	 * @param string $convert_to
	 * @return string
	 */
	private function convertStringEncoding(string $string, $convert_to = 'UTF-8')
	{
		return mb_encode_numericentity(
			htmlspecialchars_decode(
				htmlentities(
					$string,
					ENT_NOQUOTES,
					$convert_to,
					false
				),
				ENT_NOQUOTES
			),
			[0x80, 0x10FFFF, 0, ~0],
			$convert_to
		);
	}
}

```