# Theme Setup

## ACF Pro
Add the ACF repo to `composer.json`
```
"repositories": [
    ...
    {
      "type": "composer",
      "url": "https://pivvenit.github.io/acf-composer-bridge/composer/v3/wordpress-plugin/"
    }
    ...
]
```
Add the package to requirements:
```
"require": {
   ...
   "advanced-custom-fields/advanced-custom-fields-pro": "^5.9",
   ...
}

```
Building a flexible content system could benefit from this preview plugin: `"wpackagist-plugin/acf-flexible-content-preview":"1.0.6"`