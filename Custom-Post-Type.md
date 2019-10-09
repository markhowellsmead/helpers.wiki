## Capabilities

### Disallow “view” and archive links

Typical use: on a Custom Post Type which has been registered by a Plugin, the Plugin allows a single view, but you don't want a single view with your Theme. This will remove “view” / “preview” links in WordPress admin, amongst other things.

```
add_filter('register_post_type_args', function ($args, $post_type) {
    if ($post_type == 'my_custom_post_type') {
	    $args['publicly_queryable'] = false;
    }
    return $args;
}, 10, 2);
```

### Labels

```php
'labels' => [
	'name' => _x('Anmeldungen', 'Custom post type - name', 'shp_courses'),
	'singular_name' => _x('Anmeldung', 'Custom post type - singular name', 'shp_courses'),
	'add_new' => _x('Erstellen', 'Custom post type - add new', 'shp_courses'),
	'add_new_item' => _x('Neue Anmeldung erstellen', 'Custom post type - add new item', 'shp_courses'),
	'edit_item' => _x('Anmeldung bearbeiten', 'Custom post type - edit item', 'shp_courses'),
	'new_item' => _x('Neue Anmeldung', 'Custom post type - new item', 'shp_courses'),
	'view_item' => _x('Anmeldung ansehen', 'Custom post type - view item', 'shp_courses'),
	'view_items' => _x('Anmeldungen ansehen', 'Custom post type - view items', 'shp_courses'),
	'search_items' => _x('Anmeldungen durchsuchen', 'Custom post type - search items', 'shp_courses'),
	'not_found' => _x('Keine Anmeldungen gefunden.', 'Custom post type - not found', 'shp_courses'),
	'not_found_in_trash' => _x('Keine Anmeldungen im Papierkorb gefunden.', 'Custom post type - not found in trash', 'shp_courses'),
	'parent_item' => _x('Übergeordnete Anmeldung', 'Parent item', 'shp_courses'),
	'parent_item_colon' => _x('Übergeordnete Anmeldung:', 'Parent item with colon', 'shp_courses'),
	'all_items' => _x('Alle Anmeldungen', 'Custom post type - all items', 'shp_courses'),
	'archives' => _x('Anmeldungs-Archive', 'Custom post type - archives', 'shp_courses'),
	'attributes' => _x('Anmeldungs-Attribute', 'Custom post type - attributes', 'shp_courses'),
	'insert_into_item' => _x('In die Anmeldung einfügen', 'Custom post type - insert into item', 'shp_courses'),
	'uploaded_to_this_item' => _x('Zu dieser Anmeldung hochgeladen', 'Custom post type - uploaded to this item', 'shp_courses'),
	'featured_image' => _x('Anmeldungsbild', 'Custom post type - featured image', 'shp_courses'),
	'set_featured_image' => _x('Anmeldungsbild festlegen', 'Custom post type - set featured image', 'shp_courses'),
	'remove_featured_image' => _x('Anmeldungsbild entfernen', 'Custom post type - remove featured image', 'shp_courses'),
	'use_featured_image' => _x('Als Anmeldungsbild nutzen', 'Custom post type - use featured image', 'shp_courses'),
	'filter_items_list' => _x('Anmeldungsliste filtern', 'Custom post type - filter items list', 'shp_courses'),
	'items_list_navigation' => _x('Navigation der Anmeldungsliste', 'Custom post type - items list navigation', 'shp_courses'),
	'items_list' => _x('Anmeldungsliste', 'Custom post type - items list', 'shp_courses'),
	'item_published' => _x('Anmeldung veröffentlicht.', 'Custom post type - item published', 'shp_courses'),
	'item_published_privately' => _x('Anmeldung privat veröffentlicht.', 'Custom post type - item published privately', 'shp_courses'),
	'item_reverted_to_draft' => _x('Anmeldung auf Entwurf zurückgesetzt.', 'Custom post type - item reverted to draft', 'shp_courses'),
	'item_scheduled' => _x('Anmeldung geplant.', 'Custom post type - item scheduled', 'shp_courses'),
	'item_updated' => _x('Anmeldung aktualisiert.', 'Custom post type - item updated', 'shp_courses'),
	'menu_name' => _x('Anmeldungen', 'Custom post type - menu name', 'shp_courses'),
	'name_admin_bar' => _x('Anmeldung', 'Custom post type - name admin bar', 'shp_courses')
]
```