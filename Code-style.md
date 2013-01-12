### Code style guide

#### General
* Always start php file with full `<?php`, not shorten `<?`
* Do not write `?>` at the end of php files, it is not required

#### Identifiers
* Class_name
* function_name
* method_name
* CONSTANT_NAME
* $some_variable
* $Class_name - usually, variable with instance of object should have the same name as class.
* $class_property
* true, false, null

#### Maximum Line Length
Up to 160 symbols. More and more people have displays with high resolution, and it should not be a problem to have such length of line.

#### Comments
Comments with less importance may be one-line comments started with `//`, but it is better to use multi-line comments, because they get more attention from those, who will read the code:

	/**
	 * Comment here
	 */
When writing documentation, please use [PHPDocumentor’s syntax](http://www.phpdoc.org/docs/latest/for-users/phpdoc-reference.html).

#### Spaces and wrapping
Indentation should consist of 1 tab. 1 tab = 4 spaces (should be configured in you editor's settings). 

Symbol of equality `=` for every assignment on the same code level should be aligned:

	$current_page	= 1;
	$total_pages	= 10;
	$next			= 2;
Similarly for arrays:

	$array	= [
		'key'			=> 'value',
		'another_key'	=> 'value'
	];
If assignment is not inside function parameter or as condition for *if* or *while*, then tab symbol should be before `=` and 1 space after.

#### Braces
Array braces should be in shorten form `$array = [];` instead of `$array = array();`, if it is not external third-party library.

Curly braces for *if*, *for*, *while*, etc. are written in the same line, as keyword:

	if (...) {
		//Code
	} elseif (...) {
		//Code
	} else {
		//Code
	}