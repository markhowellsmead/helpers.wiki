## Update all packages to their latest versions

    npx -y npm-check-updates -u && npm install

## Install to Cyon

```bash
curl https://raw.githubusercontent.com/creationix/nvm/v0.33.1/install.sh | bash
export NVM_DIR="$HOME/.nvm"
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"
nvm install 6.10.2
npm install -g gulp
```

## Permission errors

* https://docs.npmjs.com/resolving-eacces-permissions-errors-when-installing-packages-globally

## npmjs.com

Register and use your own Node Modules.

1. Register for an account.
2. Organise Organisation membership if required. (Contact the org. admin.)
3. [Set up your NodeJS environment](https://nodesource.com/blog/configuring-your-npmrc-for-an-optimal-node-js-environment/).
4. Follow [these instructions](https://docs.npmjs.com/creating-and-publishing-scoped-public-packages) to create and publish a scoped package.

## Path

e.g. for Composer: add `export PATH="$HOME/.composer/vendor/bin:$PATH"` to *~/.bash_profile* (OSX only - Linux uses *~/.bashrc*, I think...)

## Github Package Repository

Log in using a personal access token. Then work as usual. ([More info](https://help.github.com/en/articles/configuring-npm-for-use-with-github-package-registry#authenticating-to-github-package-registry).)