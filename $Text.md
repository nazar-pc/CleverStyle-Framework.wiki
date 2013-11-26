`$Text` - is system object, that provides interface for working with multilingual texts. Instance can be obtained in such way:
```php
<?php
$Text	= \cs\Text::instance();
```

### [Methods](#methods)

<a id="methods" />
###[Up](#wrapper) Methods

`$Text` object has next public methods:
* get()
* search()
* set()
* del()
* process()

Each method accepts database id as first parameter. This database should contain tables `[prefix]text` and `[prefix]text_data` with actual structure in order to work properly (primary database already have these tables).

Group - usually module name, or module name plus some section. Label - usually id of some item or section + id. Such structure is made for simpler managing of texts.

#### bool|string get($database : int, $group : string, $label : string, $id = null : int|null, $auto_translation = true : bool, $store_in_cache = false : bool)
Get text by group and label or id. In most cases it is not needed because of `$Text->process()` method.

#### array[]|bool search($database : int, $group : string, $label : string, $text : string)
Search for text regardless language.

#### bool|string set($database : int, $group : string, $label : string, $text : string)
Set text for specified group and label.

#### bool del($database : int, $group : string, $label : string)
Delete text for specified group and label.

#### bool|string|string[] process($database : int, $data : string|string[], $auto_translation = true : bool, $store_in_cache = false : bool)
Process text, and replace {¶([0-9]+)} on real text, is used before showing multilingual information.

Example how it works:
```php
<?php
$Text		= \cs\Text::instance();
//Set text by group and label
$result		= $Text->set($this->cdb(), 'Blogs/sections/title', $id, $text);
//Process text
$content	= $Text->process($this->cdb(), $result);
```