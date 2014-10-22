This page contains css classes that CleverStyle CMS consider as special, and may style, modify and add events handlers to elements with such classes.

### General purpose styling
* `cs-pointer`
* `cs-button`
* `cs-button-compact`
* `cs-left` `cs-center` `cs-right`
* `cs-left-even` `cs-center-even` `cs-right-even`
* `cs-left-odd` `cs-center-odd` `cs-right-odd`
* `cs-left-all` `cs-center-all` `cs-right-all`

#### cs-pointer
Adds style `cursor: pointer` to element, useful for clickable icons and other elements.

#### cs-left cs-center cs-right
These classes applies corresponding text alignment to element

#### cs-left-even cs-center-even cs-right-even
These classes applies `text-align : {side}; vertical-align : middle; padding : 2px;` to every even cell of every row in `table`.

#### cs-left-odd cs-center-odd cs-right-odd
Similar to previous, but for odd cells.

#### cs-left-all cs-center-all cs-right-all
Combination of 2 previous.
In additional regardless element tag applies `text-align : {side} !important;` style.

### Elements modifications
In some cases elements may be modified in some way by system.
If some elements should not be modified automatically, `cs-no-ui` class may be added, and such elements will be skipped, or, alternatively, it is possible to extend jQuery selector in `window.no_ui_selector` variable.
Currently modifications applies automatically to next elements:
* `textarea` - [autosize](http://www.jacklmoore.com/autosize) plugin automatically applies to all textarea elements, and increases textarea size on demand when there are more information than fits into it without scrolling. 

### Functional css classes
* `cs-no-resize`
* `EDITOR, SIMPLE_EDITOR`
* `INLINE_EDITOR, SIMPLE_INLINE_EDITOR`
* `cs-tabs`

Some of these classes are connected with (transformed by) [JavaScript helpers](https://github.com/nazar-pc/CleverStyle-CMS/wiki/JavaScript-helpers) and/or with [UIkit](http://getuikit.com), so may be used with corresponding JavaScript methods and events.

#### cs-no-resize
Prevents automatic increasing of `textarea` size with jQuery plugin when content does not fit into `textarea`.

#### EDITOR, SIMPLE_EDITOR
Applies WYSIWYG editor plugin (if any installed) to specified `textarea` in default or simplified form.

#### INLINE_EDITOR, SIMPLE_INLINE_EDITOR
Applies inline WYSIWYG editor plugin (if any installed) to specified element in default, simplified or simplest form.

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

## Other
* `[data-title]`

#### [data-title]
Is not class, but elements with `data-title` attribute will obtain tooltips. Tooltip content must be stored in `data-title` attribute.
