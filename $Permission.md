`$Permission` - is system object, that provides permissions manipulating interface, instance can be obtained in such way:
```php
<?php
$Permission	= \cs\Permission::instance();
```

### [Methods](#methods) [\cs\Permission\All trait](#all-trait)

<a name="methods" />
###[Up](#) Methods

`$Permission` object has next public methods:
* add()
* get()
* set()
* del()
* get_all()

#### false|int add($group : string, $label : string)
Add permission

#### array|false get($id = null : int|null, $group = null : null|string, $label = null : null|string, $condition = 'and' : string)
Get permission data

#### bool set($id : int, $group : string, $label : string)
Set permission

#### bool del($id : int|int[])
Deletion of permission or array of permissions

#### array get_all()
Returns array of all permissions grouped by permissions groups

<a name="all-trait" />
###[Up](#) \cs\Permission\All

This trait has several protected methods and is used by `cs\Group` and `cs\User` classes. Usually there is no need to use it somewhere else.
