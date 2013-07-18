*$Storage* - is system object, that provides abstraction for storages, instance can be obtained in such way:
```php
<?php
$Storage	= \cs\Storage::instance();
```

### [Methods](#methods) [\cs\Storage\\_Abstract class](#abstract-class)

<a id="methods" />
###[Up](#wrapper) Methods

*$Storage* object has next public methods:
* storage()
* get_connections_list()
* test()

Also if there is only one configured storage it is possible to call methods of \cs\Storage\\_Abstract class directly from this object:
```php
<?php
$Storage	= \cs\Storage::instance();
$content	= $Storage->file_get_content('some_file');
```

#### cs\\Storage\\_Abstract|False_class storage($connection : int)
Method returns instance of class for storage abstraction.

Also there is simplified way to get instance - to get it as property of object:
```php
<?php
$Storage	= \cs\Storage::instance();
$storage	= $Storage->{'0'};
```

#### array|null get_connections_list($status = null : bool|null|string)
Is used for getting of successful and failed connections.

#### bool test($data : array|string)
Is used for testing of connections.

<a id="abstract-class" />
###[Up](#wrapper) \cs\Storage\\_Abstract class

This is abstract class is used as base for storage engine classes. It is described here because it shows major methods of storage abstraction.

This class has next public methods:
* connected()
* base_url()
* get_files_list()
* file()
* file_get_contents()
* file_put_contents()
* copy()
* unlink()
* file_exists()
* move_uploaded_file()
* rename()
* mkdir()
* rmdir()
* is_file()
* is_dir()
* url_by_source()
* source_by_url()

#### bool connected()
Connection state

#### string base_url()
Base url for files in this storage


All other methods works completely similar to system functions, but pay attention, paths to files should be relative (not absolute).