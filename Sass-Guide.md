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

## Dev Guide & Setup
All files in this directory have access to Tailwind's tooling and definitions via the `@apply` [syntax](https://tailwindcss.com/docs/functions-and-directives#apply). As well you can include token definitions via the generated variables in the Global directory. Some theme level definitions will be required as the project is getting setup.

### Typography
In the `sass/theme/config/_07.typography.scss` file you can define classes for each type of html template tag. Some basic definitions have been provided mostly via `@apply`ing generated tailwind rules i.e.
```sass
body {
  @apply font-sans;
}

.h1,
.h2 {
  @apply font-serif;
}
```

These definitions will want to get enhanced and built out according to the project but will jump start the work.

### Button Styles
Similar to typography in the `sass/theme/config/_05.buttons.scss` file you can define global styles for buttons on the site. Again, some basic definitions have been provided mostly via `@apply`ing generated tailwind rules. However, buttons in particualar will need to be built out according to the project designs. 
