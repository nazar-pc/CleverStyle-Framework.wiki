CleverStyle CMS doesn't have any CSS/UI framework bundled with it, since they are often not flexible enough and cause significant overhead.

Instead, system comes with CleverStyle Widgets, which is set of useful custom elements that work nicely with Shadow DOM, ready for convenient data bindings and doesn't enforce any appearance by default (namely, almost no styling by default, just support for many [CSS mixins](https://www.polymer-project.org/1.0/docs/devguide/styling.html#custom-css-mixins), so you can style them the way you need).

CleverStyle Widgets includes following elements:
* `cs-button`
* `cs-form`
* `cs-icon`
* `cs-input-text`
* `cs-label-button`
* `cs-label-switcher`
* `cs-link-button`
* `cs-nav-button-group`
* `cs-nav-dropdown`
* `cs-nav-pagination`
* `cs-nav-tabs`
* `cs-notify`
* `cs-progress`
* `cs-section-modal`
* `cs-section-switcher`
* `cs-select`
* `cs-textarea`
* `cs-tooltip`

#### cs-button
Extends native `button` element.

Attributes (also available as properties, so use whatever is more convenient):
* active - boolean, allows to force `:active` state
* force-fullsize - boolean, forces even empty button to appear as regular
* icon - string, icon from `cs-icon` element added before button contents
* icon-after - string, icon from `cs-icon` element added before button contents
* primary - boolean, allows to apply different styling to button, usually used for some key actions
* tight - boolean, affects button styling by removing space after button and placing directly before next element (useful for button groups and combining with inputs)

Properties:
* action - string, method on `bind` object to call on button click (see examples below)
* bind - object, object that contains `action` method to call on button click (see examples below)
* this - object, read-only, `this` of element, useful for data-binding
* tooltip - string, if specified, tooltip with specified content will be shown on hover

Examples:
```html
<button is="cs-button" type="button">Button</button>
<button is="cs-button" type="button" primary>Primary button</button>
<button is="cs-button" icon="book" type="button"></button>
<button is="cs-button" icon="check" on-tap="_enable" force-compact>[[L.enable]]</button>
<button is="cs-button" type="button" icon="home" force-fullsize></button>
<template is="dom-bind">
    <section is="cs-section-modal" this="{{modal}}">One Two Three</section>
    <button is="cs-button" type="button" bind="[[modal]]" action="open">Button</button>
</template>
```

#### cs-form
Extends native `form` element.

Primary purpose of element is to provide simple form styling (see example below).

Properties:
* this - read-only, `this` of element, useful for data-binding

Example (and expected markup):
```html
<form is="cs-form">
    <label>Name</label>
    <input is="cs-input-text">
    <label>Description</label>
    <textarea is="cs-textarea"></textarea>
</form>
```

#### cs-icon
Icon element, uses [FontAwesome](http://fontawesome.io/) icons set.

Attributes (also available as properties, so use whatever is more convenient):
* icon - string, icon (from FontAwesome icons set), if 2 icons separated by coma used - first icon is used as background with inverse color
* flip-x - boolean, mirror icon horizontally
* flip-xy - boolean, mirror icon vertically
* mono - boolean, fixed width icons
* rotate - number, rotate icon, can have value 0, 90, 180 or 270
* spin - boolean, makes icon spinning
* spin-step - boolean, makes spinning step-wise with 8 steps, not smooth

Properties:
* this - object, read-only, `this` of element, useful for data-binding
* tooltip - string, if specified, tooltip with specified content will be shown on hover

Examples:
```html
<cs-icon icon="home"></cs-icon>
<cs-icon icon="home" flip-x></cs-icon>
<cs-icon icon="circle home"></cs-icon>
<cs-icon icon="circle home"></cs-icon>
<cs-icon icon="spinner" spin></cs-icon>
```

#### cs-input-text
Extends native `input` element.

Attributes (also available as properties, so use whatever is more convenient):
* compact - boolean, uses automatic width computation, which is more compact that enforced styled width
* fullWidth - boolean, makes element width 100%
* tight - boolean, affects button styling by removing space after button and placing directly before next element (useful for button groups and combining with inputs)

Properties:
* this - object, read-only, `this` of element, useful for data-binding
* tooltip - string, if specified, tooltip with specified content will be shown on hover
* value - string, actually, native property, but now fires `value-change` event on any `change` or `input` event, so works nicely and more convenient with data bindings

Examples:
```html
<input is="cs-input-text">
<input is="cs-input-text" type="email" value="{{email}}">
<input is="cs-input-text" full-size>
<p>
    <input is="cs-input-text" tight>
    <button is="cs-button" icon="check">Button right after input</button>
</p>
```

#### cs-label-button
Extends native `label` element.

Element is intended to replace regular UI of `input[type=checkbox]` and/or `input[type=radio]` while using native semantic as much as possible (see example).

Attributes (also available as properties, so use whatever is more convenient):
* active - boolean, represents current state of element and its input
* first - boolean, whether current label is first in group of labels
* last - boolean, whether current label is last in group of labels

Properties:
* this - object, read-only, `this` of element, useful for data-binding
* tooltip - string, if specified, tooltip with specified content will be shown on hover
* value - string, provides unified interface for value getting and setting on any label from group, will be synchronized automatically with `input`s `checked` attribute, useful for data-binding

Example:
```html
<label is="cs-label-button">
    <input checked type="radio" value="0">
    Zero
</label>
<label is="cs-label-button">
    <input checked type="radio" value="1">
    One
</label>
```

#### cs-label-switcher
Extends native `label` element.

Completely similar to `cs-label-button` (except missing `first` and `last` attributes), but has checkbox-like UI instead of button-like in `cs-label-button`.
Example:
```html
<label is="cs-label-switcher">
    <input checked type="radio" value="0">
    Zero
</label>
<label is="cs-label-switcher">
    <input checked type="radio" value="1">
    One
</label>
```

#### cs-link-button
Extends native `a` element.

Button-like UI of link. Completely similar to `cs-button`.

Example:
```html
<a is="cs-link-button" href="/" icon="home">Home</a>
```
