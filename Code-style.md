### Code style guide

#### General
* Always start php file with full `<?php`, not shorten `<?`
* Do not write `?>` at the end of php files, it is not required
* Short tags `<?='Hello, my friend!'?>` are allowed in html, when it is necessary

#### Identifiers and case
* `Class_name`
* `function_name`
* `method_name`
* `CONSTANT_NAME`
* `$some_variable`
* `$Class_name` - usually, variable with instance of object should have the same name as class.
* `$class_property`
* `true`, `false`, `null`

#### Maximum Line Length
Up to 160 symbols. More and more people have displays with high resolution, and it should not be a problem to have such length of line.

#### Line Termination
Line termination follows the Unix text file convention. Lines must end with a single linefeed (LF) character. Linefeed characters are represented as ordinal 10, or hexadecimal 0x0A.

#### Comments
Comments with less importance may be one-line comments started with `//`, but it is better to use multi-line comments, because they get more attention from those, who will read the code:

	/**
	 * Comment here
	 */
When writing documentation, please use [PHPDocumentor’s syntax](http://www.phpdoc.org/docs/latest/for-users/phpdoc-reference.html).

#### Spaces and wrapping
Indentation should consist of 1 tab. 1 tab = 4 spaces (should be configured in you editor's settings). 

Symbol of equality `=` for every assignment on the same code level should be aligned:
```php
<?php
$current_page	= 1;
$total_pages	= 10;
$next		= 2;
```
Similarly for arrays:
```php
<?php
$array	= [
	'key'		=> 'value',
	'another_key'	=> 'value'
];
```
If assignment is not inside function parameter or as condition for *if* or *while*, then tab symbol should be before `=` and 1 space after.

If number of function parameters is great, or parameters are not variables, but result of other functions, you can write parameters in several lines with alignment:
```php
<?php
$str	= str_replace(
	[
		'a',
		'b',
		'd'
	],
	[
		'e',
		'f',
		'g'
	],
	'adiabatic'
);
```
Function (method) name on declaration is followed by space, but doesn't during calling:
```php
<?php
function foo () {
	//Code
}
foo();
```
#### Braces
Array braces should be in shorten form `$array = [];` instead of `$array = array();`, if it is not external third-party library.

Curly braces for *if*, *for*, *while*, etc. are written in the same line, as keyword:
```php
<?php
if (...) {
	//Code
} elseif (...) {
	//Code
} else {
	//Code
}
```
#### Visibility and type
Visibility may be omitted for method, if it is public, because it is public by default. Visibility is written before method type:
```php
<?php
class Example {
	protected static function processing () {
		//Code
	}
}
```
#### Namespaces
For components:

	\cs\modules\Module_name
	\cs\plugins\Plugin_name

For engines, following namespaces are used (derivative from names of core classes):

	\cs\Cache\Engine_name
	\cs\DB\Engine_name
	\cs\Storage\Engine_name
	\cs\Text\Engine_name

If several classes from other namespaces are used, get them by one `use` with alignment of each class on new line:

	use	\cs\modules\Blogs\Blogs,
		\cs\modules\Test\Test;

#### Classes and functions vs. plain code
Try to separate classes and functions declaration from other code, that use them. This is because classes and functions are relatively autonomous units, and such separation usually is a good practice.

#### SQL queries
All SQL keywords must be in uppercase:
* `SELECT`
* `INSERT`
* `FROM`

It is recommended to write every next logical part of query on new line, and also write every new table field on new line if there several:
```sql
SELECT
	`id`,
	`title`
FROM `[prefix]blogs_posts`
WHERE `id` = 5
LIMIT 1`
```

Also, every field/table name must be escaped with `` ` ``

More details, coming soon, stay tuned...