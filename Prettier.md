## Disable files from being reformatted

Files loaded and saved in VS Code for Say Hello projects are usually reformatted on save to ensure code consistency.

To exclude some files from that process, add a _.prettierignore_ file in the relevant project, e.g. in the project webroot. To exclude all files, the _.prettierignore_ file just needs to contain `*`.

See: https://prettier.io/docs/ignore.html