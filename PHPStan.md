As used in a WordPress Theme. 

## Composer dependencies

```json
{
	"require-dev": {
		"phpstan/phpstan": "^2.1",
		"szepeviktor/phpstan-wordpress": "^2.0",
		"phpstan/extension-installer": "^1.4",
		"php-stubs/wordpress-stubs": "^6.8",
		"php-stubs/wp-cli-stubs": "^2.12"
	},
	"config": {
		"allow-plugins": {
			"phpstan/extension-installer": true
		}
	},
	"scripts": {
		"phpstan": "phpstan analyse --memory-limit=2048M"
	}
}
```

## phpstan.neon

```neon
parameters:
  phpVersion: 80324
  level: 5
  excludePaths:
    - vendor/*
    - node_modules/*
  scanDirectories:
    - ../../plugins
    - ./dist/vendor
```