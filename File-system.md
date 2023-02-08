## Summarise folder sizes

`du -h`

## Get recursive list of all files in `$dir`
* https://gist.github.com/markhowellsmead/09dd2a6441fca49cf40d7b917f88b8c9

## Find all generated WordPress images

`find . -regextype posix-extended -regex ".*-[[:digit:]]{2,4}x[[:digit:]]{2,4}(@2x)?.(jpg|jpeg|png|eps|gif)" -type f`

### On Mac OS

`find -E . -type f -regex ".*-[[:digit:]]{2,4}x[[:digit:]]{2,4}(@2x)?.(jpg|jpeg|png|eps|gif)"`

## Find files or folders matching pattern (recursive in current folder)

`find . -name "*-c-default.jpg";`

### Find a folder

`find . -type d -name "src";`

### Find a file

`find . -type f -name "Plugin.php";`

## Find and delete files matching pattern (recursive in current folder)

Caution: is executed immediately with no warning.

`find . -name "*-c-default.jpg" -delete;`