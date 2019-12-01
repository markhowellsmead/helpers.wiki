## Installing and using WP CLI in a Vagrant box
See [[Vagrant#wp-cli]].

## Download and install WordPress
    wp core download
    wp core config --dbname=PROJECT_WP --dbuser=DATABASEUSER --prompt=dbpass --locale=de_CH
    wp core install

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