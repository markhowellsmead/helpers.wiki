## Crontasks

* **Check and use the paths using `which wp` ([[CLI|WP-CLI]]), not necessarily the paths in these examples!**
* Deactivate the [[WordPress]] cron call which is otherwise called on every page run by adding `define('DISABLE_WP_CRON', true);` to wp-config.php.
* Edit the cronjobs via ssh using `crontab -e`. (List what's already active using `crontab -l`.)

### Version with WP CLI

WP CLI needs to be installed on the server, e.g. in the _~/bin_ directory. (See [these instructions](https://www.cyon.ch/blog/Mit-WP-CLI-WordPress-auf-der-Kommandozeile-verwalten#:~:text=WP%2DCLI%20installieren,-Damit%20WP%2DCLI&text=Damit%20WP%2DCLI%20%C3%BCberall%20in,sie%20gleichzeitig%20in%20wp%20um.) - in German - for Cyon.)

```bash
*/5 * * * * /PATH/TO/wp cron event run --due-now --quiet --path=/WEBROOT
```

#### Multisite

Via PHP. `Wget` this file.

```php
<?php

set_time_limit(180);
require_once __DIR__ . '/wp-load.php';

$all_sites = get_sites();

foreach($all_sites as $site){
	$url = "https://{$site->domain}/wp-cron.php";
	exec("wget {$url}");
	echo "{$url} done<br>";
}
```

WP CLI version doesn't seem to work:

```bash
*/5 * * * * /PATH/TO/wp site list --path=/WEBROOT --field=url | xargs -i -n1 wp cron event run --path=/WEBROOT --due-now --url="{}"
```

#### Update plugins via WP CLI

Update all plugins at patch version every weekday at 5 a.m., then notify of any available (minor and major) plugin updates ten minutes later.

```bash
0 5 * * 1-5 /PATH/TO/wp plugin update --all --patch --quiet --path=/WEBROOT/
10 5 * * 1-5 /PATH/TO/wp plugin update --all --quiet --dry-run --path=/WEBROOT/
```

### Version with wget

Don't forget `--spider -q`, otherwise every call will generate files like _wp-cron.php.[1…]_ on the server.

`> /dev/null 2>&1` stops any emails from being sent.

```bash
MAILTO="email@example.org"
*/5 * * * * wget -q --spider https://WEBSITE/wp-cron.php > /dev/null 2>&1
```

## wp-config.php
````php
define( 'DISABLE_WP_CRON', true );
// define( 'WP_DEBUG', true ); // only on dev/staging
// define( 'WP_DEBUG_LOG', true ); // only on dev/staging
// define( 'WP_DEBUG_DISPLAY', false ); // only on dev/staging
````

## Metanet

Create using _Geplante Aufgaben_, as crontab access via SSH isn't allowed. Also, the option _Jetzt ausführen_ in Metanet's Plesk installation doesn't work with WP CLI commands. 🤦‍♂ 

```bash
/usr/bin/wp plugin update --all --patch --quiet --path=/home/httpd/vhosts/DOMAIN/httpdocs
/usr/bin/wp plugin update --all --minor --quiet --dry-run --path=/home/httpd/vhosts/DOMAIN/httpdocs
```