Superglobals `$_GET`, `$_POST`, `$_COOKIE`, `$_REQUEST` and `$_SERVER` might be not real arrays, but array-like objects, so your code should be ready for that.

For instance, you need type casting to use them in `array_merge()`:
```php
<?php
array_merge(
	[
		'foo'	=> 'bar'
	],
	(array)$_GET
)
```

Also you should never replace them with something else - you can add or remove keys, even all of them, but do not reassign entire variable to something else.

Also, `$_POST` and `$_REQUEST` superglobals will be filled automatically for `PUT`, `POST` and other methods even if request body is in JSON format.

`$_SERVER` is always a array-like object, also it have some useful [documented properties](https://github.com/nazar-pc/CleverStyle-CMS/wiki/$_SERVER).
