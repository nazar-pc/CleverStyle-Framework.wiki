`$_SERVER` is default superglobal variable in PHP ([documentation](https://php.net/manual/en/reserved.variables.server.php)).

However, using `$_SERVER` is not always convenient and secure.

For this purpose `$_SERVER` variable in CleverStyle CMS is actually wrapped in array-like object.

This means that all code that worked with regular `$_SERVER` will continue to work, but other code can benefit from some features added on to of it.

It is recommended to use such object properties instead of plain `$_SERVER` because of higher security and better hackability.

This functionality is represented by `\cs\_SERVER` class which is used in such way:
```php
<?php
$_SERVER = new \cs\_SERVER($_SERVER);
```

After this manipulation `$_SERVER` becomes an object with set of useful properties:

| Property          | Description                                                                                       |
|-------------------|---------------------------------------------------------------------------------------------------|
| language          | Language accepted by client, `''` by default                                                      |
| version           | Version accepted by client, will match `/^[0-9\.]+$/`, useful for API, `1` by default             |
| content_type      | Content type, `''` by default                                                                     |
| dnt               | Do not track                                                                                      |
| host              | The best guessed host                                                                             |
| ip                | The best guessed IP of client (based on all known headers), `$this->remote_addr` by default       |
| query_string      | Query string                                                                                      |
| referer           | HTTP referer, `''` by default                                                                     |
| remote_addr       | Where request came from, not necessary real IP of client                                          |
| request_uri       | Request uri                                                                                       |
| request_method    | Request method                                                                                    |
| secure            | Is requested with HTTPS                                                                           |
| protocol          | `http` or `https`                                                                                 |
| user_agent        | User agent                                                                                        |


If some properties of `$_SERVER` as array are modified (by anyone for whatever reason) all object properties will be recalculated.
