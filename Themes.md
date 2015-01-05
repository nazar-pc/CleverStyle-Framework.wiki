Theme is part of system, that defines appearance of website.

Theme for CleverStyle CMS should have css of UIkit theme, because it is main CSS Framework used here.
Also for proper support of web-components CSS files should either support ShadowDOM from the beginning (UIkit's CSS doesn't), or pass it to special converter.

Converter is located at `service_scripts/make_css_shadow_dom_ready.php`.
Usage is simple:
* `php service_scripts/make_css_shadow_dom_ready.php path/to/style.css`
* `php service_scripts/make_css_shadow_dom_ready.php path/to/in.css path/to/out.css`

Theme should have at least `index.html` or `index.php` file.

All themes are located in `themes` directory.
