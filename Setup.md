# Theme Setup

## Install Dependencies
Getting started you will need to install theme dependencies with npm. 

1. Navigate to the theme directory in your project folder
2. Run `npm i` to install packages

## Initial Styles
To get tailwind up an running you will need to compile its definitions.

1. Navigate to the theme directory in your project folder
2. Run `npm run tw.build` to build styles

## ACF Pro
Advanced Custom Fields is a very helpful plugin for WordPress that lets you edit metadata on posts.

1. Add the ACF repo to `composer.json`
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
2. Add the package to requirements:
```
"require": {
   ...
   "advanced-custom-fields/advanced-custom-fields-pro": "^5.9",
   ...
}
```
3. Run `composer update` to install.
Building a flexible content system could benefit from this preview plugin: `"wpackagist-plugin/acf-flexible-content-preview":"1.0.6"`

## Development
To start developing for the the theme you can run the webpack compiler for Twig, Sass, and JS using `npm run start`. If you're just editing PHP you do not need to run the compiler.