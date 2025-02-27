## Run multiple custom commands concurrently

From [Alain Schlesser](https://twitter.com/schlessera/status/1395408801155719171). 

_Note the & - this is what executes the command as a background process and returns control to the shell for the next iteration._

```bash
for ID in $(wp post list --post_type=sht_ranking --field=ID); do
    wp sht cachefill rankingcounts $ID &
done
```

## fromlive.sh

## replacedomains.sh

Replace all .ch domains with the equivalent .test domains in a local multisite environment.

```bash
#!/bin/bash

# Ensure WP-CLI is installed
if ! command -v wp &> /dev/null; then
    echo "Error: WP-CLI is not installed."
    exit 1
fi

# Get all site domains from WordPress Multisite
SITES=$(wp site list --field=url)

# Iterate through each site and update the domain
for SITE in $SITES; do
    OLD_DOMAIN=$(echo "$SITE" | awk -F/ '{print $3}')
    NEW_DOMAIN="${OLD_DOMAIN/.ch/.test}"

    if [[ "$OLD_DOMAIN" != "$NEW_DOMAIN" ]]; then
        echo "Updating $OLD_DOMAIN to $NEW_DOMAIN..."
        
        # Update site URL
        wp search-replace "$OLD_DOMAIN" "$NEW_DOMAIN" --all-tables --network --skip-columns=guid --precise --quiet
        
        echo "Updated: $OLD_DOMAIN → $NEW_DOMAIN"
    fi
done

echo "All domains updated."
````