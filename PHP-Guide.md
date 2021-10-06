# Theme PHP
The ThinkWP Starter Theme is build with Timber and Twig on top of traditional WordPress tooling. Bringing Twig templates in to WP allows template markup to be separated from theme logic; as such the directory structure is built around that as an organizing principle.

## Structure
Overall WordPress's [template hierarchy](https://developer.wordpress.org/themes/basics/template-hierarchy/) has been maintained. At the top level of the theme folder you'll find php files containing template rendering logic, theme functions, and helper classes. The difference is comes in how those are deployed on load.

### functions.php
As Timber is written as a class that's meant to be extended by a theme, theme logic and functions have been moved to a class that's instantiated in functions.php. That class and supporting files live in the `lib` directory.

### class-theme.php
The main file where the Theme class extends [Timber\Site](https://timber.github.io/docs/reference/timber-site/) class. The constructor for the class is where you can add WordPress actions, filters, and hooks that reference methods defined in the body of the class using the following syntax:
```php
add_action( 'wp_hook_name', [ $this, 'name_of_method' ], $args... );
```
Further down in the Theme class:
```php
public function name_of_method( $args ) {
   ...
}
```
If you need to reference a function inside a twig template you can add it to [the timber context](https://timber.github.io/docs/guides/functions/) as well you can add values to the global timber context available to all twig templates, [see menu example](https://timber.github.io/docs/guides/menus/#setting-up-a-menu-globally).

For complete documentation see our [Twig in WordPress doc](https://github.com/thinkshout/thinkwp-starter-theme/wiki/TWIG-In-WordPress).

### wp-template-file.php
All template files live in the top level of the theme. The structure and naming follows WordPress's template hierarchy. Each file is used to setup individual contexts for and then render a Twig template file that contains template markup for the template. For more info see the [index.phg example](https://timber.github.io/docs/getting-started/theming/#the-index-page).

### Custom Page Templates
If you need to create a [page template](https://developer.wordpress.org/themes/template-files-section/page-template-files/) for the project you can do so in the `templates` directory following along with timber rendering conventions.

### Custom Post Types
If you need [custom post types](https://developer.wordpress.org/reference/functions/register_post_type/) in the theme there's a [built in helper class](https://github.com/thinkshout/thinkwp-starter-theme/blob/main/lib/helpers/class-custom-post-type.php) and [theme function](https://github.com/thinkshout/thinkwp-starter-theme/blob/6bf78721e6e98362b6801bc12de178ef31808789/lib/class-theme.php#L82) to do so.

To add a custom post type to the theme you add an instantiation of the `Custom_Post_Type` class to the functions `theme_name_post_types` array:
```php
$theme_name_post_types = [
   'articles' => new Custom_Post_Type( 'Resource', 'Resources', 'dashicons-media-document', 6, true, [ 'post_tag' ], [ 'title' ] ),
];
```

The `foreach` below the array in the function will instantiate the post type using the `add_to_wp` method.

### Custom Taxonomies
Similar to [custom post types](https://github.com/thinkshout/thinkwp-starter-theme/wiki/PHP-Guide/_edit#custom-post-types) if you need [custom taxonomies](https://developer.wordpress.org/reference/functions/register_taxonomy/) there's helper code baked into the theme to get you started.

To add a custom taxonomy simply instantiate the `Custom_Taxonomy` class in the `$theme_name_taxonomies` array in the theme method:
```php
$theme_name_taxonomies = [
   'varieties' => new Custom_Taxonomy( 'Variety', 'Varieties', false, true, [ 'resource' ] ),
];
```

Again, a the `foreach` below the array in the function will instantiate the taxonomy using the `add_to_wp` method.