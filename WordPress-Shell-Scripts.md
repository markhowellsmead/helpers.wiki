## Run multiple custom commands concurrently

From [Alain Schlesser](https://twitter.com/schlessera/status/1395408801155719171). 

_Note the & above - this is what executes the command as a background process and returns control to the shell for the next iteration._

```bash
for ID in $(wp post list --post_type=sht_ranking --field=ID); do
    wp sht cachefill rankingcounts $ID &
done
```