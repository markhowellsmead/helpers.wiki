## Crontasks

* **Check and use the paths using `which wp` ([[CLI|WP-CLI]]), not necessarily the paths in these examples!**
* Deactivate the [[WordPress]] cron call which is otherwise called on every page run by adding `define('DISABLE_WP_CRON', true);` to wp-config.php.
* Edit the cronjobs via ssh using `crontab -e`. (List what's already active using `crontab -l`.)

### Version with WP CLI

WP CLI needs to be installed on the server, e.g. in the _~/bin_ directory. (See [these instructions](https://www.cyon.ch/blog/Mit-WP-CLI-WordPress-auf-der-Kommandozeile-verwalten#:~:text=WP%2DCLI%20installieren,-Damit%20WP%2DCLI&text=Damit%20WP%2DCLI%20%C3%BCberall%20in,sie%20gleichzeitig%20in%20wp%20um.) - in German - for Cyon.)

*Note* that this example runs using a specific version of PHP. Make sure that the correct path is set to the PHP binary.

```bash
*/5 * * * * /usr/local/bin/php81 /PATH/TO/wp cron event run --due-now --quiet --path="/WEBROOT"
```

### Version with wget

Don't forget `--spider -q`, otherwise every call will generate files like _wp-cron.php.[1…]_ on the server.

`> /dev/null 2>&1` stops any emails from being sent.

```bash
MAILTO="email@example.org"
*/5 * * * * wget -q --spider https://WEBSITE/wp-cron.php > /dev/null 2>&1
```

### Multisite

#### PHP version

```php
<?php
set_time_limit(3600);

if (!defined('ABSPATH')) {
    require_once __DIR__ . '/wp-load.php';
}
if (is_multisite()) {
    $sites = get_sites();

    foreach ($sites as $site) {
        $site_url = trailingslashit(get_site_url($site->blog_id));
        wp_remote_get($site_url . 'wp-cron.php?doing_wp_cron');

        sleep(2);
    }
}
```

Then

    */5 * * * * wget -q --spider https://WEBSITE/sht-multisite-cron.php > /dev/null 2>&1

#### Shell version

Add as _crontasks.sh_ and make executable with `chmod +x crontasks.sh`.
Then call this file from the crontab using `sh /full/webroot/path/crontasks.sh`.
This script will only work on network-enabled installations.

```bash
#!/bin/bash
# Copyright © 2015 Bjørn Johansen
# This work is free. You can redistribute it and/or modify it under the
# terms of the Do What The Fuck You Want To Public License, Version 2,
# as published by Sam Hocevar. See http://www.wtfpl.net/ for more details.
#
# Via https://servebolt.com/help/article/how-to-setup-server-side-cron-for-wordpress-multisite/

WP_PATH="/full/webroot/path"

# Check if WP-CLI is available
if ! hash wp 2>/dev/null; then
echo "WP-CLI is not available"
exit
fi

# If WordPress isn't installed here, we bail
if ! $(wp core is-installed --path="$WP_PATH" --quiet --network); then
echo "WordPress is not network-installed here: ${WP_PATH}"
exit
fi

# Get a list of site URLs
if $(wp core is-installed --path="$WP_PATH" --quiet --network);
then
SITE_URLS=`wp site list --fields=url --archived=0 --deleted=0 --format=csv --path="$WP_PATH" | sed 1d`
fi

# Loop through all the sites
for SITE_URL in $SITE_URLS
do

# Run all event hooks that are due
for EVENT_HOOK in $(wp cron event list --format=csv --fields=hook,next_run_relative --url="$SITE_URL" --path="$WP_PATH" | grep now$ | awk -F ',' '{print $1}')
do
wp cron event run "$EVENT_HOOK" --url="$SITE_URL" --path="$WP_PATH" --quiet
#echo "Ran ${EVENT_HOOK} on ${SITE_URL}"
done
done
```

#### Update plugins via WP CLI

Update all plugins at patch version every weekday at 5 a.m., then notify of any available (minor and major) plugin updates ten minutes later.

```bash
0 5 * * 1-5 /PATH/TO/wp plugin update --all --patch --quiet --path=/WEBROOT/
10 5 * * 1-5 /PATH/TO/wp plugin update --all --quiet --dry-run --path=/WEBROOT/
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

## Greyd
```php
<?php

/**
 * GREYD Cron runner for Multisite
 * 
 * This script is designed to run the WordPress cron system for each site in a Multisite network. 
 * It will be triggered by an external cron job (e.g., via cPanel or server cron) and will make non-blocking HTTP requests to the wp-cron.php endpoint of each site to ensure that scheduled tasks are executed.
 * 
 * If the log file directory cannot be created or is not writable, an email will be sent to the admin and the script will terminate with an error message.
 * 
 * Author: Mark Howells-Mead
 * Date: 2026-03-24
 */

// Set nocache headers to prevent caching of the cron page
header("Cache-Control: no-cache, no-store, must-revalidate");
header("Pragma: no-cache");
header("Expires: 0");

ini_set('memory_limit', '1024M');
set_time_limit(7200);

if (!defined('ABSPATH')) {
    require_once __DIR__ . '/wp-load.php';
}

// Pass in ?sendmail=your@email.de to receive email notifications about the cron execution.
$mailto_address = false;
$mailto = isset($_GET['sendmail']) ? filter_var($_GET['sendmail'], FILTER_VALIDATE_EMAIL) : false;
if ($mailto) {
    $mailto_address = is_email($mailto) ? $mailto : false;
}

// Initialize timing and path variables so they're available regardless of multisite state
$micro_start = microtime(true);
$mktime = date_i18n('Y-m-d H:i:s', current_time('timestamp'));
$wpPath = isset($_SERVER['DOCUMENT_ROOT']) ? rtrim($_SERVER['DOCUMENT_ROOT'], '/') : ABSPATH;
$logFileNameDate = date_i18n('Y-m-d', current_time('timestamp'));
$sites = [];
$logFile = "{$wpPath}/wp-content/uploads/greyd-cron/{$logFileNameDate}.log";

if (is_multisite()) {

    @mkdir("{$wpPath}/wp-content/uploads/greyd-cron", 0755, true);

    if (!is_dir("{$wpPath}/wp-content/uploads/greyd-cron") || !is_writable("{$wpPath}/wp-content/uploads/greyd-cron")) {
        if (is_email($mailto_address)) {
            wp_mail($mailto_address, 'GREYD Cron Error', "Failed to create log directory: {$wpPath}/wp-content/uploads/greyd-cron");
        }
        die("Failed to create log directory: greyd-cron");
    }

    file_put_contents($logFile, "Cron starting…\n", FILE_APPEND);

    $sites = get_sites(['public' => 1, 'deleted' => 0, 'archived' => 0, 'spam' => 0]);

    foreach ($sites as $site) {
        // Uses HTTPS but disables SSL verification to ignore certificate/name mismatch
        $site_url = set_url_scheme(get_site_url($site->blog_id) . '/wp-cron.php?doing_wp_cron', 'https');

        wp_remote_get($site_url, [
            'timeout' => 20,
            'blocking' => false,
            'sslverify' => false,
        ]);

        //sleep(2);

        $endTime = date_i18n('Y-m-d H:i:s', current_time('timestamp'));
        file_put_contents($logFile, "Cron $site_url finished at: $endTime\n", FILE_APPEND);
    }

    file_put_contents($logFile, "---\n", FILE_APPEND);
}

// Remove old log files (older than 60 days)
$files_to_clear = glob("{$wpPath}/wp-content/uploads/greyd-cron/*.log");
$files_cleared = 0;
if (count($files_to_clear) > 0) {
    foreach ($files_to_clear as $file) {
        if (is_file($file) && (time() - filemtime($file)) > 60 * 24 * 60 * 60) {
            unlink($file);
            $files_cleared++;
        }
    }
}

// Used for logging the cron processing time and email summary
$micro_end = microtime(true);

// Now that the cron has completed, we can log the processing time and email a summary to the admin.
$mktime_complete = date_i18n('Y-m-d H:i:s', current_time('timestamp'));
$processing_time = $micro_end - $micro_start;

if (is_email($mailto_address)) {
    $message = [];
    $message[] = "Cron completed at: " . $mktime_complete . ' after running for ' . count($sites) . ' sites.';
    $message[] = "Processing time: " . number_format($processing_time, 6) . " seconds";
    $message[] = "Log file: " . basename($logFile);
    $message[] = $files_cleared . " files cleared";

    wp_mail($mailto_address, 'GREYD Cron completed', implode("\n", $message));
}
?>
<html>

<head>
    <title>GREYD Cron</title>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta http-equiv="Cache-Control" content="no-cache, no-store, must-revalidate" />
    <meta http-equiv="Pragma" content="no-cache" />
    <meta http-equiv="Expires" content="0" />
</head>

<body>
    <h1>GREYD Cron</h1>
    <p>Last run: <?php echo esc_html($mktime_complete); ?></p>
    <p>That was a fun <?php echo number_format($processing_time, 6); ?> seconds…</p>

    <?php if (is_email($mailto_address)) { ?>
        <p>A summary email has been sent to <?php echo esc_html($mailto_address); ?>.</p>
    <?php } ?>

</body>

</html>
```