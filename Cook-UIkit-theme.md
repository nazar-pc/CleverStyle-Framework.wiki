[UIkit](https://github.com/uikit/uikit) themes are not suitable for CleverStyle CMS out of the box because of few reasons:
* no ShadowDOM support
* redundant font files

That is why to use customized UIkit theme you need to apply few additional tweaks to CSS file.

### ShadowDOM support
There is special script `service_scripts/make_css_shadow_dom_ready.php` that will convert any CSS into such that will work with ShadowDOM:
```bash
php service_scripts/make_css_shadow_dom_ready.php themes/CleverStyle/css/aa.uikit.almost-flat.min.css
```
Original file with be replaced with modified, you can run script without arguments to read more about its usage.

### Redundant font files [optional]
UIkit comes with multiple font formats while WOFF format is supported by all major browsers and there is no need to bundle more than one file format.
If you think so too - just remove manually inclusion of all font formats except WOFF, you can easily find corresponding place by searching for `fonts` in css file.


### LESS files
Also it is good idea to bundle LESS file with theme configuration inside theme itself because for newer versions of UIkit you'll need to regenerate CSS file using this configuration.

### uk-active support for dropdown items
As of UIkit 2.17 this feature [become broken](https://github.com/uikit/uikit/issues/699) and UIkit developers do not want to fix it, so we need to do this also:
in minified css file replace `.uk-nav-dropdown>li>a:focus` with `.uk-nav-dropdown>li>a:focus,.uk-nav-dropdown>li.uk-active>a`
