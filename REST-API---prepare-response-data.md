## Usage

```php
$companies = $this->entriesByUser($user->ID);

if (empty($companies)) {
	return new WP_REST_Response([], 200);
}

return $this->prepareRestResponse(data: $companies, single: false, request: $request);
```

```php
private function prepareRestResponse(mixed $data, WP_REST_Request $request, bool $single = false): WP_REST_Response|null
{
	if (is_null($data)) {
		return null;
	}

	$return_single = false;

	if ($single) {
		$return_single = true;
		$data = [$data];
	}

	$return = [];

	$controller = new WP_REST_Posts_Controller($this->post_type);

	foreach ($data as $entry) {
		$entry_data = $controller->prepare_item_for_response($entry, $request);
		$return[] = $controller->prepare_response_for_collection($entry_data);
	}

	if ($return_single) {
		return new WP_REST_Response($return[0], 200);
	}

	return new WP_REST_Response($return, 200);
}
```