# BS Custom (ct-custom)

A custom WordPress theme built on the [Underscores](https://underscores.me/) (`_s`) starter theme as a test project. On top of the starter it adds a theme options page in the WordPress admin, rendered with Smarty templates and saved over AJAX, plus extra Customizer settings for the homepage.

## Features

- Theme options page in the admin for contact and branding details: phone, fax, address, social networks and logo upload
- Options saved through `wp_ajax_*` handlers (`core/admin_ajax_trait.php`), with toast notifications and a Dashicons picker in the admin UI
- Admin page markup written as Smarty templates (`template-admin/`)
- Customizer additions, including homepage settings (`inc/customizer_homepage.php`)
- Homepage template (`homepage.php`)
- Everything Underscores ships with: HTML5 templates, custom header, custom logo and menus, sidebar layouts, RTL stylesheet, Jetpack and WooCommerce integration hooks
- Translation-ready (text domain `ct-custom`)

## Requirements

- WordPress
- PHP with Composer dependencies available — Smarty 5 is already committed under `vendor/`

## Installation

1. Copy or clone this repository into `wp-content/themes/ct-custom`.
2. Make sure the `compile/` and `cache/` folders are writable by the web server; Smarty writes compiled templates there.
3. Activate **BS Custom** under Appearance → Themes.

To reinstall the PHP dependencies:

```bash
composer install
```

## Project structure

```
ct-custom/
├── functions.php        # theme class: setup, scripts, admin page, AJAX hooks
├── core/                # admin AJAX handlers
├── inc/                 # Customizer, template tags, helpers, WooCommerce, Jetpack
├── template-admin/      # Smarty templates for the theme options page
├── template-parts/      # content partials
├── config/              # Smarty config (main_config.ini)
├── compile/, cache/     # Smarty compiled templates and cache
├── assets/, js/         # styles and scripts
├── layouts/             # sidebar layout stylesheets
├── languages/           # translation template
└── vendor/              # Composer dependencies (Smarty)
```

## Credits

Based on Underscores, © 2012–2017 Automattic, Inc.

## License

GNU General Public License v2 or later — see [LICENSE](LICENSE).
