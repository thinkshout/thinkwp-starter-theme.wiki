# Using Sass
Overall you'll most likely be writing far fewer lines of Sass thanks to the [Tailwind tooling](https://github.com/thinkshout/thinkwp-starter-theme/wiki/Tailwind-Guide) of the theme. However, sass files are here to act as a supplement to Tailwind styles in places like typography classes, component specific tweaks, button styles, etc. See below for the b-b-b-breakdown.

## Sass Folder Structure
The sass folder is initially structured into 4 directories:
- [Global](https://github.com/thinkshout/thinkwp-starter-theme/tree/main/sass/global)
- [Theme](https://github.com/thinkshout/thinkwp-starter-theme/tree/main/sass/theme)
- [Pages](https://github.com/thinkshout/thinkwp-starter-theme/tree/main/sass/pages)
- [Components](https://github.com/thinkshout/thinkwp-starter-theme/tree/main/sass/components)

Each directory houses sass files that have access to [token definitions](https://github.com/thinkshout/thinkwp-starter-theme/wiki/Setup#design-system-setup), tailwind utilities, mixins, functions, and variable definitions.

### Global
This directory is the landing zone for generated variable definition files and should generally be left unedited. The two files here will provide both a map of all tokens as well as individual variables for each. Changes to either of these files will be overwritten but the `npm run start` command.

### Theme
This directory contains the [config directory](https://github.com/thinkshout/thinkwp-starter-theme/tree/main/sass/theme/config) and the [theme.scss](https://github.com/thinkshout/thinkwp-starter-theme/blob/main/sass/theme/theme.scss) file. The config directory houses ordered individual sass files that make up global class, function, and mixin definitions.

### Pages
This directory contains page level styles that aren't handled for by component tailwind classes. If you need to override a given page hero or another page section, add a file with the corresponding page-title to this directory and include those rules.

### Components
This directory is similar to the Pages directory in that it's meant for edge case overrides, fine grain tweaks, or tailwind definition grouping for individual components. Adding a file with the component-name and using [bem](http://getbem.com/introduction/) syntax you can include those rules.


