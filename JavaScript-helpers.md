JavaScript helpers makes some operations on frontend much simpler to use.

Currently there are two automatic JavaScript helpers:
* [autosize of textarea elements](https://github.com/nazar-pc/CleverStyle-CMS/wiki/Useful-css-classes#elements-modifications)
* [Creation of tabs](https://github.com/nazar-pc/CleverStyle-CMS/wiki/Useful-css-classes#cs-tabs)

Both helpers works automatically, so there is no need to write any JS code to use them.

There are also some more helpers that you may use when you need them:
* $(..).cs().tabs()
* $(..).cs().modal()
* $(..).cs().tooltips_inside()
* $(..).cs().pagination_inside()
* $(..).cs().radio_buttons_inside()
* $(..).cs().tabs_inside()
* $(..).cs().connect_to_parent_form()
* $.cs.simple_modal()

#### $(..).cs().tabs()
Tabs with UIkit.

Required DOM structure `* + *`, where first element contains list of tabs, and second element content of each tab, plugin must be applied to the first element

#### $(..).cs().modal()
Dialog with UIkit.

Required DOM structure `* > *`, plugin must be applied to the root element.
If child element is not present - content will be automatically wrapped with `<div>`

#### $(..).cs().tooltips_inside()
Enabling tooltips inside ShadowDOM, should be called on `element.shadowRoot`

#### $(..).cs().pagination_inside()
Enabling dynamic pagination inside ShadowDOM, should be called on `element.shadowRoot`

#### $(..).cs().radio_buttons_inside()
Enabling radio buttons inside ShadowDOM, should be called on `element.shadowRoot`

#### $(..).cs().tabs_inside()
Enabling tabs inside ShadowDOM, should be called on `element.shadowRoot`

#### $(..).cs().connect_to_parent_form()
Connecting form elements in ShadowDOM to form element higher in DOM tree, should be called on `element.shadowRoot`

#### $.cs.simple_modal(content, close = false, width)
Simple wrapper around `$(...).cs().modal()` with inner form.
All content will be inserted into modal form, optionally it is possible to add close button and set width.

Returns jQuery Root modal element, it is possible to use .cs().modal() on it and listen for events.
