`$L` - is system object, that provides multilingual interface functionality, instance can be obtained in such way:
```php
<?php
$L	= \cs\Language::instance();
```

`$L` is used only because it is short for frequent usage

### [Methods](#methods) [Properties](#properties) [Interfaces](#interfaces) [Constants](#constants) [Triggers](#triggers) [\cs\Language\Prefix class](#prefix-class)

<a id="methods" />
###[Up](#wrapper) Methods

`$L` object has next public methods:
* init()
* get()
* set()
* format()
* time()
* to_locale()
* change()

#### init($active_languages : string[], $language : string)
Method for initialization, is used by system.

#### string get($item : string, $language = false : bool|string)
Get translation.
```php
<?php
$L		= \cs\Language::instance();
$module_name	= $L->get('module_name');
```

Also there is simplified way to get translation - to get it as property of object:
```php
<?php
$L		= \cs\Language::instance();
$module_name	= $L->module_name;
```

#### set($item :array|string, $value = null : null|string)
Method is used to set translation.

#### string format($name : string, $arguments : string[])
Method is used for formatted translation. Example:

translation (in json file)

	"hello":"Hello, %s!"
usage
```php
<?php
$L	= \cs\Language::instance();
$L->format('hello', ['my friend']);
```

Translation string should be formatted according to [sprintf()](http://www.php.net/manual/en/function.sprintf.php) PHP function.

Also there is simplified way to get formatted string - to get it as result of calling of object function:
```php
<?php
$L	= \cs\Language::instance();
$L->hello('my friend');
```

This way is more natural. You can specify as much arguments as you need.

#### string time($in : int, $type : string)
Is used to convert seconds to string representation of specified type.

Of course, it works with string endings (to realize this properly, `$L->time` property is used).

#### string to_locale($data : string|string[], $short_may = false : bool)
Converts date (only date as for now) obtained with *date()* PHP function to locale translation (translates months names and days of week).

#### bool change($language : string)
Method for language changing (usually is called by system automatically, and set language to user specific).

<a id="properties" />
###[Up](#wrapper) Properties

`$L` object has next public properties:

* clanguage
* time
* clanguage_en*
* clang*
* cregion*
* _datetime_long*
* _datetime*
* _date*
* _time*

\* actually are not properties, they are translations, but are widely used and should be mentioned here.

#### clanguage
Current language (in original writing):
* English
* Русский
* Українська

#### time
May be set to closure to be used by `$L->time()` instead of built-in mechanism, to provide proper endings of words for some languages.

#### clanguage_en
English lowercase variant of language name:
* english
* russian
* ukrainian

#### clang
ISO 639-1 language code:
* en
* ru
* uk

#### cregion
ISO 3166-1 Alpha-2 region code:
* us
* ru
* ua

#### _datetime_long
Long format of date and time for `date()` PHP function

#### _datetime
Short format of date and time for `date()` PHP function

#### _date
Short format of date for `date()` PHP function

#### _time
Short format of time for `date()` PHP function

<a id="interfaces" />
###[Up](#wrapper) Interfaces

* JsonSerializable

#### JsonSerializable
Object implements `JsonSerializable` interface and allows getting of all translations of current language in JSON format (it is used by system in order to have access to translations in JavaScript).

<a id="constants" />
###[Up](#wrapper) Constants

`$L` object doesn't defines global constants by itself, but uses some optional constants that impacts on its behavior. As for now there is only one constant, that is used there:
* FIXED_LANGUAGE

#### FIXED_LANGUAGE
If defined as true - `$L->change()` method will work only once, and language will be as it is set in basic configuration in *config/main.json* file.

<a id="triggers" />
###[Up](#wrapper) Triggers

`$L` object supports only one trigger:
* System/general/languages/load

#### System/general/languages/load
This trigger is running at language changing to allow third-party components add their own translations. Array:

	[
		'clanguage'			=> clanguage
		'clang'				=> clang
		'cregion'			=> cregion
		'clanguage_en'		=> clanguage_en
	]
is set as parameter for trigger, all necessary language and locale aspects are given with trigger to determine exact translation.

<a id="prefix-class" />
###[Up](#wrapper) \cs\Language\Prefix class

This class is used for simplified work with languages, when using common prefix.
It includes methods for getting of translations just like `cs\Language` class, but automatically adds prefix specified in constructor to every item.
Next methods are available:

* get
* format
* time *
* to_locale *

\* prefixes are not added because there is no need for that.