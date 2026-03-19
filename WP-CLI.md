## Install WP CLI

Regular:

    curl -O https://raw.githubusercontent.com/wp-cli/builds/gh-pages/phar/wp-cli.phar
    mv wp-cli.phar wp
    chmod +x wp
    echo 'PATH=$PATH:$HOME/bin' >> ~/.bash_profile
    echo 'export PATH' >> ~/.bash_profile
    source ~/.bash_profile

If ~/bin not writable:

    mkdir ~/sayhellobin && cd ~/sayhellobin
    curl -O https://raw.githubusercontent.com/wp-cli/builds/gh-pages/phar/wp-cli.phar
    mv wp-cli.phar wp
    chmod +x wp
    echo 'PATH=$PATH:$HOME/sayhellobin' >> ~/.bash_profile
    echo 'export PATH' >> ~/.bash_profile
    source ~/.bash_profile

## Installing and using WP CLI in a Vagrant box
See [[Vagrant#wp-cli]].

## Usage at Cyon/Hostpoint

* [Install WP CLI into Cyon hosting](https://www.cyon.ch/support/a/wp-cli-auf-webhosting-installieren)
* [Use a specific version of PHP on the command line](https://www.cyon.ch/support/a/php-standardversion-fur-die-kommandozeile-festlegen)

## Download and install WordPress
    wp core download
    wp core config --dbname=PROJECT_WP --dbuser=DATABASEUSER --prompt=dbpass --locale=de_CH
    wp core install

## Socket error

If you get a socket error on the live server, first check that you're using the appropriate value for `DB_HOST`.

### Hostpoint

    define('DB_HOST', 'SERVERUSER.mysql.db.internal');
### Metanet

    /** Tell WP-CLI to use TCP instead of socket connection */
    if ( defined( 'WP_CLI' ) && WP_CLI ) {
        define('DB_HOST', '127.0.0.1:3306');
    } else {
        define('DB_HOST', 'localhost');
    }

## Transfer WordPress database
…to the local dev environment. Connect to the server via SSH and create a GZIP file of the database content.

    wp db export - | gzip > ~/example.org.sql.gz

Exit SSH and download the file into the local webroot.

    cd path/to/webroot/
    scp -r user@example.org:~/example.org.sql.gz example.org.sql.gz
    gunzip example.org.sql.gz

If you're running a Vagrant environment, `vagrant ssh` into the VM and then navigate to the webroot. Otherwise, remain in the local webroot.

Then import the database file.

    wp db import example.org.sql

Replace the live domain with the development domain by using <code>wp search-replace</code>. This is an intelligent search-and-replace, so serialised data won't break.

    wp search-replace example.org example.dev --dry-run
    wp search-replace example.org example.dev

The same function, but for a multisite installation:

    wp search-replace example.org example.dev --network

The same function, but with an SSL live site and a non-SSL development site:

    wp search-replace https://example.org http://example.dev

The same but for a Multisite installation:

    wp search-replace https://example.org http://example.dev --network

Convert a single domain in a Multisite installation to run using SSL:

    wp search-replace http://example.org https://example.dev --network

## Batch delete posts

    wp post delete --force $(wp post list --post_type=product --format=ids)

## Delete all generated thumbnail files

This isn't WP CLI. **Backup your uploads folder first** and only use if you know what you're doing! Run this in your *uploads* folder.

    find . -regextype posix-extended -regex ".*-[[:digit:]]{2,4}x[[:digit:]]{2,4}(@2x)?.(jpg|jpeg|png|eps|gif)" -type f -exec rm {}  \;

## Migrate single site out of a Multisite

Using the [MU-Migration](https://github.com/10up/MU-Migration/) package for WP CLI, by 10up.

Install the package. Using Local by Flywheel, you need to force a higher php.ini value.

````bash
php -d memory_limit=512M "$(which wp)" package install 10up/mu-migration --allow-root
````

Use the package in the multisite installation.

````bash
wp mu-migration export all subsite.zip --blog_id=3 --uploads --plugins --themes
````

Download the ZIP and import it to the new single-site installation.

````bash
wp mu-migration import all subsite.zip --new_url=newdomain.hello
````

Run a `search-replace` on the new database to be sure.

````bash
wp search-replace olddomain.ch newdomain.hello
````

## Update remote servers using wp-cli.yml

See https://make.wordpress.org/cli/handbook/guides/running-commands-remotely/.

### Remote Bash path for WP CLI

```bashrc
#.bashrc
PATH="$HOME/bin:$PATH"
```

### wp-cli.yml

```yml
    @live
      ssh: server:full_webroot_path
```

### update-live.sh

Command file: run from `~/Projects` root locally.

```bash
#!/usr/bin/env bash

# Get mode from command line argument
mode="$1"

# Check if mode is provided
if [ -z "$mode" ]; then
    echo "Usage: $0 <mode>"
    echo "Modes: plugin, theme, core"
    exit 1
fi

# Determine the update command based on the mode
case "$mode" in
    plugin)
        update_command="wp @live plugin update --all"
        ;;
    theme)
        update_command="wp @live theme update --all"
        ;;
    core)
        update_command="wp @live core update"
        ;;
    *)
        echo "Invalid mode: $mode"
        echo "Valid modes: plugin, theme, core"
        exit 1
        ;;
esac

# List of folders to update
folders=(
    "project1"
    "project2"
    "project3"
)

for folder in "${folders[@]}"; do
    echo "Updating $folder..."
    cd "$folder" || continue
    $update_command
    cd ..
done
```

## Transfer a local site to the live server (tolive.sh)

* https://github.com/markhowellsmead/helpers/blob/master/wordpress/CLI/tolive-matomo.sh

## Export Matomo tables 

Useful when transferring a staging site to live, so that existing statistical self-hosted Matomo data is not lost.

    # Before main import:
    wp @live db export matomo.sql --tables=$(wp @live db tables --all-tables | grep '^wp_matomo' | paste -sd, -)
    
    # After main import:
    wp @live import matomo.sql && ssh $SERVER -A "cd $WEBROOT && rm matomo.sql"
