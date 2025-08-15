## Installation

Sites run via Docker (DDEV).

* https://craftcms.com/docs/5.x/install.html

### Database connections with DDEV

    CRAFT_DB_SERVER=db
    CRAFT_DB_PORT=3306
    CRAFT_DB_DATABASE=db
    CRAFT_DB_USER=db
    CRAFT_DB_PASSWORD=db

## Mailpit

* https://mysite.ddev.site:8026/

## Craft CLI

### Commands

* https://craftcms.com/docs/5.x/reference/cli.html

### Errors

    Exception 'craft\errors\DbConnectException' with message 'Craft CMS can’t connect to the database.'

If you're using ddev to run the local site, call e.g. `ddev craft help` and *not* `php craft help`.

## Download site to local via command line

```bash
#!/bin/bash
SSH_SERVER=""
REMOTE_PORT=""
WEBROOT=""
DOMAIN1_LIVE=""
DOMAIN1_DEV=""
DB_USER=""
DB_PASSWORD=""
DB_NAME=""
TODAY=$(date +%Y%m%d-%H:%M:%S)
DUMP_NAME="${DB_NAME}_${TODAY}.sql"

# Dump DB on remote server
ssh -p $REMOTE_PORT $SSH_SERVER "cd $WEBROOT && mysqldump -h 127.0.0.1 --protocol=TCP -u $DB_USER --password=$DB_PASSWORD $DB_NAME > $WEBROOT/$DUMP_NAME"

# Download dump
scp -P $REMOTE_PORT $SSH_SERVER:$WEBROOT/$DUMP_NAME .

# Remove dump from server
ssh -p $REMOTE_PORT $SSH_SERVER "rm $WEBROOT/$DUMP_NAME"

# Download site files (excluding .DS_Store)
rsync -azP -e "ssh -p $REMOTE_PORT" $SSH_SERVER:$WEBROOT . --exclude=".DS_Store"
```