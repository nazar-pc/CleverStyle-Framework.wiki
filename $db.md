`$db` - is system object, that provides abstraction for databases, instance can be obtained in such way:
```php
<?php
$db	= \cs\DB::instance();
```

### [Methods](#methods) [Properties](#properties) [\cs\DB\\_Abstract class](#abstract-class) [\cs\DB\Accessor class](#accessor-trait)

<a name="methods" />
###[Up](#) Methods

`$db` object has next public methods:
* db()
* db_prime()
* get_connections_list()
* test()

Also if there is only one configured database it is possible to call methods of `\cs\DB\\_Abstract` class directly from this object:
```php
<?php
$db	= \cs\DB::instance();
$query	= $db->q(
	"SELECT `id`
	FROM `[prefix]users`
	LIMIT 1"
);
```
#### cs\\DB\\_Abstract|False_class db($database_id : int)
Method returns instance of class for database abstraction. This object guaranteed will have read access to database.

Also there is simplified way to get instance - to get it as property of object:
```php
<?php
$db	= \cs\DB::instance();
$cdb	= $db->{'0'};
```
#### cs\\DB\\_Abstract|False_class db_prime($database_id : int)
Similar to `db()`, but guaranteed will have write access to database. These two methods were separated in order to balance load on DB when database replication is used.

Also there is simplified way to get instance - to get it as result of calling of object function:
```php
<?php
$db	= \cs\DB::instance();
$cdb	= $db->{'0'}();
```
#### array|null get_connections_list($status = null : bool|null|string)
Is used for getting of successful, failed and mirror connections.

#### bool test($data : array|string)
Is used for testing of connections.

<a name="properties" />
###[Up](#) Properties

`$db` object has next public properties:

* queries
* time

#### queries
Total number of queries performed to all databases.

#### time
Time taken to perform all queries to all databases.

<a name="abstract-class" />
###[Up](#) \cs\DB\\_Abstract class

This is abstract class is used as base for database engine classes. It is described here because it shows major methods of database abstraction.

This class has next public methods:
* q()
* aq()
* n()
* f()
* fa()
* fs()
* fas()
* qf()
* qfa()
* qfs()
* qfas()
* insert()
* id()
* affected()
* free()
* columns()
* tables()
* s()
* server()
* db_type()
* database()
* queries()
* query()
* time()
* connecting_time()

#### false|object|resource q($query : string|string[], $params = [] : string|string[], $param = null : string)
Query method. `$query` may be SQL string or array of strings. Strings may be formatted according to [sprintf()](http://www.php.net/manual/en/function.sprintf.php) PHP function. In this case `$params` argument may contain array of arguments for formatting of string, another way - to specify arguments as arguments of this method started from second argument.

For example:
```php
<?php
$db	= \cs\DB::instance();
$query	= $db->q(
	"SELECT `id`
	FROM `[prefix]users`
	WHERE `login`	= '%s'
	LIMIT %d",
	$login,
	1
);
```
Every parameter, passed in such way will have escaped special characters for use in an SQL statement.

#### false|object|resource aq($query : string|string[], $params = [] : string|string[], $param = null : string)
Asynchronous query method. Is used in cases when it is not necessary to wait and get results of query.

Similar to `q()` method.

#### false|int n($query_result : object|resource)
Get number of selected rows.

#### array|false|string f($query_result : object|resource, $single_column = false : bool, $array = false : bool, $indexed = false : bool)
Fetch a result row

#### array|false|string fa ($query_result : object|resource, $single_column = false : bool, $indexed = false : bool)
Similar to `f()` with `$array = true`

#### false|string fs ($query_result : object|resource, $array = false : bool, $indexed = false : bool)
Similar to `f()` with `$single_column = true`

#### false|string[] fas ($query_result : object|resource, $indexed = false : bool)
Similar to `f()` with `$array = true` and `$single_column = true`

#### array|false|string qf ($query : array|string, $single_column = false : bool, $array = false : bool, $indexed = false : bool)
Combination of `q()` and `f()`. `$query` may be string, array (first parameter string or array of strings, other arguments for string formatting, as it is for `q()` method)

For example:
```php
<?php
$db	= \cs\DB::instance();
$query	= $db->qf([
	"SELECT `id`
	FROM `[prefix]users`
	WHERE `login`	= '%s'
	LIMIT %d",
	$login,
	1
]);
```
Notice, that in this case we specify all arguments related to `$query` as array, elements of which will be used for `::q()` call.

If there is only one argument - array can be omitted:
```php
<?php
$db	= \cs\DB::instance();
$query	= $db->qf(
	"SELECT COUNT(`id`) as `count`
	FROM `[prefix]users`"
);
```

#### array|false qfa ($query : array|string, $single_column = false : bool, $indexed = false : bool)
Combination of `q()` and `fa()`

#### false|int|string qfs ($query : array|string, $array = false : bool, $indexed = false : bool)
Combination of `q()` and `fs()`

#### false|int[]|string[] qfas ($query : array|string, $indexed = false : bool)
Combination of `q()` and `fas()`

#### int id()
Returns id of last inserted row

#### bool insert($query : string, $params : array|array[], $join = true : bool)
Method for simplified inserting of several rows

For example:
```php
<?php
$db	= \cs\DB::instance();
$result	= $db->insert(
	"INSERT INTO `[prefix]table`
	(
		`id`,
		`value`
	) VALUES (
		'%s',
		'%s'
	)",
	[
		[
			1,
			'Value 1'
		],
		[
			2,
			'Value 2'
		],
		[
			3,
			'Value 3'
		]
	]
);
```

#### int affected()
Returns number of row affected by last query

#### free($query_result : object|resource)
Free result memory

#### false|string[] columns($table : string, $like = false : false|string)
Get columns list of table

#### false|string[] tables($like = false : false|string)
Get tables list

#### string|string[] s($string : string|string[], $single_quotes_around = true : bool)
Preparing string for using in SQL query. SQL Injection Protection.
Is used automatically with query string formatting.

#### string server()
Get information about server

#### bool connected()
Connection state

#### string db_type()
Database type (lowercase, for example *mysql*)

#### string database()
Database name

#### array queries()
Queries array, has 3 properties:
* num - total number of performed queries
* time - array with time of each query execution
* text - array with text text of each query

#### array query()
Last query information, has 2 properties:
* time - execution time
* text - query text

#### int time()
Total working time (including connection, queries execution and other delays)

#### float connecting_time()
Connecting time

<a name="accessor-trait" />
###[Up](#) \cs\DB\Accessor trait

This is trait, that is used by other classes in order to simplify work with database.

This class has next public methods:
* db()
* db_prime()

And one protected abstract method:
* cdb()

#### DB\_Abstract|False_class db()
Similar to `$db->db()`

#### DB\_Abstract|False_class db_prime()
Similar to `$db->db_prime()`

#### abstract protected int cdb()
This is abstract method, that should be defined in classes, that use this trait. Method return integer index of database in system configuration.
