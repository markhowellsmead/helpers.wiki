## Crontasks

* Check the paths using `which wp` ([[CLI|WP-CLI]]) <s>and `which php`</s>.
* Deactivate the [[WordPress]] cron call which is otherwise called on every page run by adding `define('DISABLE_WP_CRON', true);` to wp-config.php.
* Edit the cronjobs via ssh using `crontab -e`. (List what's already active using `crontab -l`.)

### Version with WP CLI

...which needs to be installed on the server, e.g. in the _~/bin_ directory.

```bash
*/5 * * * * ~/bin/wp cron event run --due-now --quiet --path=/WEBROOT
```

#### Update plugins via WP CLI

Update all plugins at patch version every weekday at 5 a.m., then notify of any available minor and major plugin updates ten minutes later.

```bash
0 5 * * 1-5 /usr/local/bin/wp plugin update --all --patch --quiet --path=/WEBROOT/
10 5 * * 1-5 /usr/local/bin/wp plugin update --all --minor --quiet --dry-run --path=/WEBROOT/
10 5 * * 1-5 /usr/local/bin/wp plugin update --all --major --quiet --dry-run --path=/WEBROOT/
```

### Version with wget

```bash
MAILTO="email@example.org"
*/5 * * * * wget https://WEBSITE/wp-cron.php > /dev/null 2>&1
0 5 * * 1-5 /usr/local/bin/wp plugin update --all --patch --quiet --path=/WEBROOT/
0 6 * * 1-5 /usr/local/bin/wp plugin update --all --minor --quiet --dry-run --path=/WEBROOT/
```

### Old version

The following syntax worked with no issues between 2012 and 2021. The `wget`version above is recommended for Cyon servers.

```bash
*/5 * * * * /usr/bin/php /WEBROOT/wp-cron.php > /dev/null 2>&1
```

## wp-config.php
````php
define( 'DISABLE_WP_CRON', true );
// define( 'WP_DEBUG', true ); // only on dev/staging
// define( 'WP_DEBUG_LOG', true ); // only on dev/staging
// define( 'WP_DEBUG_DISPLAY', false ); // only on dev/staging
````

## Metanet

Create using _Geplante Aufgaben_ as crontab access via SSH isn't allowed. Also, the option _Jetzt ausführen_ in Metanet's Plesk installation doesn't work with WP CLI commands. 🤦‍♂ 

```bash
/usr/bin/wp plugin update --all --patch --quiet --path=/home/httpd/vhosts/DOMAIN/httpdocs
/usr/bin/wp plugin update --all --minor --quiet --dry-run --path=/home/httpd/vhosts/DOMAIN/httpdocs
```