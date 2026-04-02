## PHPCS

### .vscode/settings.json

Add this file to the repository with the following settings. These override the global settings in _~/Library/Application Support/Code/User/settings.json_.

    {
    	"phpcs.enable": true,
    	"phpcs.standard": "phpcs.xml",
    	"phpcs.run": "onSave",
    	"phpcs.useCache": true
    }