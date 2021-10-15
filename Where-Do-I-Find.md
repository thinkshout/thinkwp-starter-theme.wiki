In a WordPress project, go from the project root to `web/wp-content/themes/custom/[your theme name]. Within your custom theme, you'll find:

## [CSS](https://github.com/thinkshout/thinkwp-starter-theme/tree/main/assets/css)
_assets > css_

This file structure is similar to atomic design. Base holds the foundation 🌱 , Common define our more complex design system pieces 🌷 , Components are reusable combinations made of base utilities and primitives with maybe a few custom adjustments 💐, and pages are collections of components, common, and base styles. 

Using utilities and commons means the amount of custom code needed for components and pages will be a lot less. 

**Recommendation:** Add tailwind and utility class styles in the twig template to make the markup readable, and the CSS directory clean. See [how that works in the style guide template](https://github.com/thinkshout/thinkwp-starter-theme/blob/dace40dbfd83e8a4bb6627e0994793bbaffd802d/views/pages/page-style-guide.twig#L141).  

### 🪵 base
Generated CSS custom properties (variables). Style Dictionary turns our JSON into custom properties. This file gets overwritten, so don't alter it. As well, there are:
- html overrides (base.css)
- utility class definitions (utilities.css)


### :seedling: common 
Common defines atomic level elements for the site (buttons, typography, design elements, etc.), things that the components and pages have in common.

Common includes:
- button-links.css
- design-elements.css
- typography.css

Design elements might include a custom layout style, or component spacing that will be reused on the site, and involves combining a few base styles into one across break points. 

For example, you could add custom card padding that combines utility classes to create a consistent styles across breakpoints.
This applies padding `sm`, and at the `md` breakpoint applies medium padding.
  
```
.p-card {
  @apply p-sm md:p-md;
}
```

### :tulip: theme
Primitives are micro-components. They are used throughout the site to build other components, and are made up of 2 or more utilities and tokens. 

They include:
- Buttons and links
- Design elements
- And typography

Here's a sample of what it could look like to define a typographic style. `@apply` is used to use tailwind classes.
```
.h2 {
  @apply font-semibold;
  font-size: var(--font-size-3xl);
  line-height: var(--line-height-taut);

  @media (--bp-md) {
    font-size: var(--font-size-4xl);
  }

  a,
  a & {
    @apply hover:underline focus:underline;
  }
}
```


### :bouquet: components
Components are more complex design system elements, like a card or modal. They are used throughout the site, and are mostly built from utilities for layout and spacing, and primitives for typography and buttons. Any additional styles that are needed are added here. 


### :deciduous_tree: pages
Page styles. 

## [JS](https://github.com/thinkshout/thinkwp-starter-theme/tree/main/assets/js)
_assets > JS_
Project JavaScript

## [Templates](https://github.com/thinkshout/thinkwp-starter-theme/tree/main/views)
_[theme_name] > views_

### Components
The `components` directory in `views` is for templates that are reusable and "included" throughout the site. You can reuse a twig template by using this syntax. Variables are automatically passed to the included template as long as they're defined with the same name in the parent twig template. 
`{% include('components/component-name.html.twig') %}`

This directory is also the home of the styleguide template. 

### Samples
Starter twig templates that match the design starter Figma file. 

