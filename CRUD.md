`\cs\CRUD` - special system trait, that provides create/read/update/delete methods for faster development

### [Methods](#methods) [Data model](#data-model) [Example](#example)

<a name="methods" />
###[Up](#) Methods

CRUD defines next 4 obvious methods and 4 additional as `protected`:

* create
* read
* update
* delete
* create_simple, read_simple, update_simple, delete_simple

#### false|int create($table : string, $data_model : Closure[]|string[], $arguments : array)
Method is for creation of new items. `$arguments` should contain all elements of `$data_model` except first one `id`.
All items, that are now described in model will be skipped.

#### array|false read($table : string, $data_model : Closure[]|string[], $id : int|int[])
Method is for reading of items. `$arguments` should contain only one element `id`.

#### bool update($table : string, $data_model : Closure[]|string[], $arguments : array)
Method is for updating of items. `$arguments` should contain all elements of `$data_model`.
All items, that are now described in model will be skipped.

#### bool delete($table : string, $data_model : Closure[]|string[], $id : int|int[])
Method is for deletion of items. `$arguments` should contain only one element `id`.

#### create_simple, read_simple, update_simple, delete_simple
There 4 methods are similar to the methods above with one simple difference - they do not have `$table` and `$data_model` arguments - they are expected to be a properties of class

<a name="data-model" />
###[Up](#) Data model
Data model is an array with first required item `id` (which corresponds to `id` autoincrement column in DB table) and one or more other items.
All items names should coincide with corresponding names of columns in DB table.
Items are keys of array, values are types of keys.

```json
{
	"id"		: "int",
	"title"		: "text",
	"content"	: "ml:html"
}
```

There are 6 types:
* int
* float
* text
* html
* set
* `ml:` prefix and `$this->data_model_ml_group`
* Closure

#### int, float
These two types can have 3 forms of writing:

* int
* int:{min}
* int:{min}..{max}

`{min}` and `{min}:{max}` allows to limit range of possible values

```json
{
	"id"		: "int",
	"user"		: "int:1",
	"status"	: "int:0..1",
	"score"		: "float"
}
```

#### text, html
These two types can have 3 forms of writing:

* text
* text:{length}
* text:{length}:{ending}

`{length}` and `{length}:{ending}` allows to limit maximum possible length of string, and optionally specify ending which will be added after cutting (`...` by default).

`text` and `html` are both processed by `xap()` function, but `$html` argument in first case is `text` and in second `true`.

#### set
This type allows you to enumerate all possible values, and if given argument doesn't match any of mentioned here - first specified value will be taken.
Syntax:

* set:{first value},{second value},{third value}

`{first value}`, `{second value}` and `{third value}` are possible values, you can write as many of them as you need, separated with `,`.

If you'll try to pass `5` here, then as it doesn't match any of mentioned - `{first value}` will be taken as default.

#### `ml:` prefix and `$this->data_model_ml_group`
It is possible to prefix `text` and `html` types with `ml:` to specify that this field is multilingual.

In such case this field will be automatically by `cs\Text` (about [cs\Text class](https://github.com/nazar-pc/CleverStyle-CMS/wiki/$Text)).

To work with this prefix `$this->data_model_ml_group` protected property should be created.

Multilingual group and label are composed in such way:
* `$group = $this->data_model_ml_group.'/'.$primary_key_field` - `$primary_key_field` very often is integer autoincrement `id`, but any others are supported as well
* `$primary_key_field_value` - depending on situation may be integer autoincrement `id` or any other supported

All this multilingual operations works on all methods (creation, reading, updating and deletion) of this trait.

`[prefix]texts` and `[prefix]texts_data` tables are assumed to be present in the same DB returned by `$this->cdb()` method (about `$this->cdb()` in [cs\DB\Accessor trait](https://github.com/nazar-pc/CleverStyle-CMS/wiki/$db#accessor-trait)).

#### Closure
If `Closure` was specified - it will be called with single parameter and must return processed value:

```php
<?php
function ($string) {
	return xap($string, false);
}
```

This allows to provide custom, more complex processing of input data.

<a name="example" />
###[Up](#) Example

```php
<?php
namespace	cs\modules\News;
use		cs\CRUD,
		cs\Singleton;
class News {
	use	CRUD,
		Singleton;
	/**
	 * News data model
	 */
	protected $data_model = [
		'id'		=> 'int',
		'title'		=> 'text:255',
		'content'	=> 'html'
	];
	/**
	 * Table name
	 */
	protected $table = '[prefix]news';
	/**
	 * Required because \cs\CRUD trait uses trait \cs\DB\Accessor
	 */
	protected cdb () {
		return Config::instance()->module('News')->db('news');
	}
	function add ($title, $content) {
		return $this->create($this->table, $this->data_model, func_get_args());
	}
	function get ($id) {
		return $this->read($this->table, $this->data_model, $id);
	}
	function set ($id, $title, $content) {
		return $this->update($this->table, $this->data_model, func_get_args());
	}
	function del ($id) {
		return $this->delete($this->table, $id);
	}
}
```

Usually, `func_get_args()` is used for `$arguments` argument.

Simpler case when using methods with `_simple` suffixes:

```php
<?php
namespace	cs\modules\News;
use		cs\CRUD,
		cs\Singleton;
class News {
	use	CRUD,
		Singleton;
	/**
	 * News data model
	 */
	protected $data_model = [
		'id'		=> 'int',
		'title'		=> 'text:255',
		'content'	=> 'html'
	];
	/**
	 * Table name
	 */
	protected $table = '[prefix]news';
	/**
	 * Required because \cs\CRUD trait uses trait \cs\DB\Accessor
	 */
	protected cdb () {
		return Config::instance()->module('News')->db('news');
	}
	function add ($title, $content) {
		return $this->create_simple(func_get_args());
	}
	function get ($id) {
		return $this->read_simple($id);
	}
	function set ($id, $title, $content) {
		return $this->update_simple(func_get_args());
	}
	function del ($id) {
		return $this->delete_simple($id);
	}
}
```
