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
* $Class_name - usually, variable with instance of object should have tha same name as class.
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