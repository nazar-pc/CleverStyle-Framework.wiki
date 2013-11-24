*h* class is used for HTML generation (mostly) in accordance with the standards of HTML5 (and/or XHTML), and with useful syntax extensions for simpler usage.

It is based on [BananaHTML](https://github.com/nazar-pc/BananaHTML), so you can refer to its documentation, only extensions for BananaHTML are described here.

### [Pseudo-tags](#pseudo-tags) [Constants](#constants)

<a id="pseudo-tags" />
###[Up](#wrapper) Pseudo tags

Such tags in fact are shortcuts for more complicated specific structures:
* icon
* info

#### icon
Renders icon with `span` tag from set of UIkit icons:
```php
h::icon(
	'plus',
	[
		'data-title'	=> 'Plus'
	]
)
```
results
```html
<span class="ui-icon ui-icon-plus cs-info" data-title="Plus" style="display: inline-block; margin-bottom: -2px;">
	&nbsp;
</span>
```
As you can see, it is possible to use other attributes here, for example, `data-title`.

#### info
Special pseudo-tag, is used by system. It uses translations as source of information for content, and takes into account system configuration option *Show tooltips*:
```php
h::info('section_path')
```
results
```html
<span class="cs-info" data-title="Section path info">
	Section path
</span>
```
Where *Section path* from `$L->section_path` and *Section path info* from `$L->section_path_info`.

<a id="constants" />
###[Up](#wrapper) Constants

h class doesn't defines global constants by itself, but uses some optional constants that impacts on its behavior. As for now there is only one constant, that is used there:
* XHTML_TAGS_STYLE

#### XHTML_TAGS_STYLE
If this constant can be set in `config/main.php`If this constant can be set in `config/main.php` file.