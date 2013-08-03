`$Core` - is system object, that responses for some core functionality. This is first system object, which is created, instance can be obtained in such way:
```php
<?php
$Core	= \cs\Core::instance();
```

Object provides loading of base system configuration, API requests sending.

### [Methods](#methods) [Constants](#constants)

<a id="methods" />
###[Up](#wrapper) Methods

`$Core` object has next public methods:
* get()
* set()
* api_request()

#### bool|string get($item : string)
Getting of base configuration parameter (which are defined in configuration file).

Also there is simplified way to get item - to get it as property of object:
```php
<?php
$Core	= \cs\Core::instance();
$Core->get('timezone');
$Core->timezone;
```

#### set($item : string, $value : string)
Setting of base configuration parameter (available only at object construction, i.e. from file *config/main.php*). Also works with items as properties:
```php
<?php
$Core			= \cs\Core::instance();
$Core->set('parameter', 'value');
$Core->parameter	= 'value';
```

#### array api_request($path : string, $data : mixed)
Is used for api requests. Such requests will be called for every physical mirror (excluding current).
```php
<?php
$Core	= \cs\Core::instance();
$Core->api_request('System/admin/cache/clean_pcache/api');
```

<a id="constants" />
###[Up](#wrapper) Constants

At creation `$Core` object defines several global constants:
* DOMAIN

#### DOMAIN
Domain of main mirror