`$Group` - is system object, that provides groups manipulating interface, instance can be obtained in such way:
```php
<?php
$Group	= \cs\Group::instance();
```

### [Methods](#methods) [Properties](#properties) [Triggers](#triggers)

<a id="methods" />
###[Up](#wrapper) Methods

`$Group` object has next public methods:
* add()
* get()
* set()
* del()
* get_all()
* get_permissions()
* set_permissions()
* del_permissions_all()

#### bool|int add($title : string, $description : string)
Add new group

#### array|bool|mixed get($group : int, $item = false : bool|string)
Get group data

#### bool set($data : array, $group : int)
Set group data

#### bool del($group : int)
Delete group

#### array|bool get_all()
Get list of all groups

#### array get_permissions($group : int)
Get group permissions

#### bool set_permissions($data : array, $group : int)
Set group permissions

#### bool del_permissions_all($group : int)
Delete all permissions of specified group

<a id="triggers" />
###[Up](#wrapper) Triggers

`$Group` object supports next triggers:
* System/Group/Group/add
* System/Group/Group/del/before
* System/Group/Group/del/after

#### System/Group/Group/add
Is running after successful group addition. Parameters array:

	[
		'id'	=> group_id
	]

#### System/Group/Group/del/before
Is running before group deletion. Parameters array:

	[
		'id'	=> group_id
	]

#### System/Group/Group/del/after
Is running after group deletion. Parameters array:

	[
		'id'	=> group_id
	]