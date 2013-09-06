Work with cookies in CleverStyle CMS is done with functions `_getcookie()` and `_setcookie()` (`cs.getcookie()` and `cs.setcookie()` in JavaScript).

This functions were added in order to simplify work with cookies. They account system settings like domain, path, prefix for cookies and make it simpler to set cookies with these parameters.

In general, `_setcookie()` works like system function (excluding several parameters were skipped), but after setting some value, it will be placed in `$_COOKIE` variable (in contrast with behavior of `setcookie()` function).