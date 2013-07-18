*$Key* - is system object, that provides functionality of keys generation. Keys are used for security purposes, have expiration date, and may be accompanied with some additional information. Also, keys may be stored in different databases (for different purposes), instance can be obtained in such way:
```php
<?php
$Key	= \cs\Key::instance();
```

### [Methods](#methods)

<a id="methods" />
###[Up](#wrapper) Methods

*$Key* object has next public methods:
* add()
* get()
* del()
* generate()

#### bool|string add($database : int|object, $key : bool|string, $data = null : null|mixed, $expire = 0 : int)
Adding key into specified database

#### bool|mixed get($database : int, $key : string, $get_data = false : bool)
Check key existence and/or getting of data stored with key. After this key will be deleted automatically.

#### bool del($database : int, $key : string)
Key deletion from database

#### string generate($database : int)
Generates guaranteed unique key. Usually is not used, because key may become non-unique before actual usage, and it may be generated during key addition operation.