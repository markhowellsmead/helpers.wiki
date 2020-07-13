## Crontasks

* Check the paths using `which wp` ([[CLI|WP-CLI]]) and `which php`.
* Deactivate the [[WordPress]] cron call which is otherwise called on every page run by adding `define('DISABLE_WP_CRON', true);` to wp-config.php.
* Edit the cronjobs via ssh using `crontab -e`. (List what's already active using `crontab -l`.)

```bash
MAILTO="email@example.org"
*/5 * * * * /usr/bin/php /WEBROOT/wp-cron.php > /dev/null 2>&1
0 5 * * 1-5 /usr/local/bin/wp plugin update --all --patch --quiet --path=/WEBROOT/
0 6 * * 1-5 /usr/local/bin/wp plugin update --all --minor --quiet --dry-run --path=/WEBROOT/
```

## wp-config.php
````php
define( 'DISABLE_WP_CRON', true );
define( 'WP_DEBUG', true );
define( 'WP_DEBUG_LOG', true );
define( 'WP_DEBUG_DISPLAY', false );
````