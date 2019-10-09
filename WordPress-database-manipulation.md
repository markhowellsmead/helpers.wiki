**Some of this code can destroy your website, database and server if used incorrectly. Only use it if you're 100% sure what you're doing. Copy+paste of this code is dangerous.**

## Delete all posts of a custom post type

```php
$sql = "DELETE a,b,c FROM wp_posts a LEFT JOIN wp_term_relationships b ON (a.ID = b.object_id) LEFT JOIN wp_postmeta c ON (a.ID = c.post_id) WHERE a.post_type = '$post_type';";
```