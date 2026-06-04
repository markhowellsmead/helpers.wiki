## PHPCS

### .vscode/settings.json

_Since 4.6.2026_

Add this file to the root of the repository with the following settings. These override the global settings in _~/Library/Application Support/Code/User/settings.json_ - for some reason, some of these rules don't cascade down properly from the _Application Support_ version.

    {
        "phpcs.enable": true,
        "phpcs.standard": "phpcs.xml",
        "phpcbf.onsave": true,
        "phpcbf.standard": "phpcs.xml",
        "phpsab.standard": "phpcs.xml",
        "editor.codeActionsOnSave": {
            "source.fixAll": "explicit",
            "source.fixAll.phpcs": "explicit"
        },
        "phpcs.showWarnings": false,
        "prettier.requireConfig": false,
        "editor.defaultFormatter": "esbenp.prettier-vscode",
        "editor.formatOnSave": true
    }
