This page contains css classes that CleverStyle CMS consider as special, and may style, modify and add events handlers to elements with such classes.

### General purpose styling
* `cs-pointer`
* `cs-table`
* `cs-table-borderless`
* `cs-button`
* `cs-button-compact`
* `cs-left` `cs-center` `cs-right`
* `cs-left-even` `cs-center-even` `cs-right-even`
* `cs-left-odd` `cs-center-odd` `cs-right-odd`
* `cs-left-all` `cs-center-all` `cs-right-all`

#### cs-pointer
Adds style `cursor: pointer` to element, useful for clickable icons and other elements.

#### cs-table
Applies `uk-table uk-table-condensed uk-table-hover` [UIkit](http://getuikit.com) classes to element.

#### cs-table-borderless
Applies 100% width to table element.

#### cs-button
Applies `uk-button` [UIkit](http://getuikit.com) classes to element, makes it look like button.

#### cs-button-compact
Applies `uk-button` [UIkit](http://getuikit.com) classes to element, makes it look like button, and decreases padding size to make button smaller.

#### cs-left cs-center cs-right
These classes applies corresponding text alignment to element

#### cs-left-even cs-center-even cs-right-even
These classes applies `text-align : {side}; vertical-align : middle; padding : 2px;` to every even cell of every row in `table`.

#### cs-left-odd cs-center-odd cs-right-odd
Similar to previous, but for odd cells.

#### cs-left-all cs-center-all cs-right-all
Combination of 2 previous.
In additional regardless element tag applies `text-align : {side} !important;` style.

### Form elements styling
In general, forms and inputs are styled automatically, using [UIkit](http://getuikit.com) front-end framework.
If some elements should not be styled automatically, `cs-no-ui` class may be added, and such elements will be skipped.
Currently styling applies automatically to next form elements:
* `input[type=radio]` - as switcher with several positions
* `input[type=checkbox]` - like previous, may be either stand-alone checkbox or group of checkboxes
* `button, input[type=button], input[type=submit]` - styled as buttons, similarly to applying of `cs-button` class, but `cs-button-compact` may be used here as well
* `input, select, textarea` - other inputs types are styled similarly to each other and does not change much (background, border, rounded corners)

### Functional css classes
* `cs-no-resize`
* `EDITOR, SIMPLE_EDITOR`
* `INLINE_EDITOR, SIMPLE_INLINE_EDITOR, SIMPLEST_INLINE_EDITOR`
* `cs-info`
* `cs-tabs`
* `cs-dialog`

Some of these classes are connected with (transformed by) [JavaScript helpers](https://github.com/nazar-pc/CleverStyle-CMS/wiki/JavaScript-helpers) and/or with [UIkit](http://getuikit.com), so may be used with corresponding JavaScript methods and events.

#### cs-no-resize
Prevents automatic increasing of `textarea` size with jQuery plugin when content does not fit into `textarea`.

#### EDITOR, SIMPLE_EDITOR
Applies WYSIWYG editor plugin (if any installed) to specified `textarea` in default or simplified form.

#### INLINE_EDITOR, SIMPLE_INLINE_EDITOR, SIMPLEST_INLINE_EDITOR
Applies inline WYSIWYG editor plugin (if any installed) to specified element in default, simplified or simplest form.

#### cs-info
Elements with this class will obtain tooltips. Tooltip content must be stored in `data-title` or `title` attribute.
[h PHP class](https://github.com/nazar-pc/CleverStyle-CMS/wiki/h) adds `cs-info` class automatically if `data-title` attribute is specified.

#### cs-tabs
Convert element into tabs with [UIkit](http://getuikit.com). Requires such html markup:

```html
<ul class="cs-tabs">
	<li>First tab title</li>
	<li>Second tab title</li>
</ul>
<div>
	<div>Content of the first tab</div>
	<div>Content of the second tab</div>
</div>
```

`ul` tag for tabs is not required, it can be any element, that contains children elements with tabs titles, and is followed with container of tabs contents.

#### cs-dialog
Converts element into modal dialog with [UIkit](http://getuikit.com). Required html markup:

```html
<div class="cs-dialog">
	<div>
		Content here
	</div>
</div>
```

If `.cs-dialog > *` is not present (if just plain text inside), content will be wrapped with `div` automatically.

Also, if `.cs-table` or `.cs-table > *` have `title` attribute - its value will be wrapped with `h3` and putted inside dialog as its title.