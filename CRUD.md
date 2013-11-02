CRUD - special system trait, that provides create/read/update/delete methods for faster development

### [Methods](#methods) [Data model](#data-model) [Example](#example)

<a id="methods" />
###[Up](#wrapper) Methods

CRUD defines next 4 obvious methods as `protected`:

* create
* read
* update
* delete

#### create($table : string, $data_model : Closure[]|string[], $arguments : array)
Method is for creation of new items. `$arguments` should contain all elements of `$data_model` except first one `id`.
All items, that are now described in model will be skipped.

#### read($table : string, $data_model : Closure[]|string[], $arguments : array)
Method is for reading of items. `$arguments` should contain only one element `id`.

#### update($table : string, $data_model : Closure[]|string[], $arguments : array)
Method is for updating of items. `$arguments` should contain all elements of `$data_model`.
All items, that are now described in model will be skipped.

#### delete($table : string, $data_model : Closure[]|string[], $arguments : array)
Method is for deletion of items. `$arguments` should contain only one element `id`.

<a id="data-model" />
###[Up](#wrapper) Data model
Data model is an array with first required item `id` (which corresponds to `id` autoincrement column in DB table) and one or more other items.
All items names should coincide with corresponding names of columns in DB table.
Items are keys of array, values are types of keys.

```json
[
	"id"		: "int",
	"title"		: "text",
	"content"	: "html"
]
```

There are 5 types:
* int
* float
* text
* html
* Closure

#### int, float
These two types can have 3 forms of writing:

* int
* int:{min}
* int:{min}..{max}

`{min}` and `{min}:{max}` allows to limit range of possible values

```json
[
	"id"		: "int",
	"user"		: "int:1",
	"status"	: "int:0..1",
	"score"		: "float"
]
```

#### text, html
These two types can have 3 forms of writing:

* text
* text:{length}
* text:{length}:{ending}

`{length}` and `{length}:{ending}` allows to limit maximum possible length of string, and optionally specify ending which will be added after cutting (`...` by default).

`text` and `html` are both processed by `xap()` function, but `$html` argument in first case is `text` and in second `true`.

#### Closure
If instead of `Closure` was specified - it will be called with single parameter and must return processed value:

```php
<?php
function ($string) {
	return xap($string, false);
}
```

This allows to provide custom, more complex processing of input data.

<a id="example" />
###[Up](#wrapper) Example

```php
<?php
namespace	cs\modules\News;
use		cs\CRUD,
		cs\Singleton;
class News {
	use	CRUD,
		Singleton;;
	/**
	 * News data model
	 */
	protected $data_model = [
		'id'		=> 'int',
		'title'		=> 'text:255',
		'content'	=> 'html'
	];
	/**
	 * Required because \cs\CRUD trait uses trait \cs\DB\Accessor
	 */
	protected cdb () {
		return Config::instance()->module('News')->db('news');
	}
	function add ($title, $content) {
		return $this->create('[prefix]news', $this->data_model, func_get_args());
	}
	function get ($id) {
		return $this->read('[prefix]news', $this->data_model, func_get_args());
	}
	function set ($id, $title, $content) {
		return $this->update('[prefix]news', $this->data_model, func_get_args());
	}
	function del ($id) {
		return $this->delete('[prefix]news', $this->data_model, func_get_args());
	}
}
```

Usually, `func_get_args()` is used for `$arguments` argument.