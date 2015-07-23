`$Group` - is system object, that provides groups manipulating interface, instance can be obtained in such way:
```php
<?php
$Group	= \cs\Group::instance();
```

### [Methods](#methods) [Triggers](#triggers)

<a name="methods" />
###[Up](#) Methods

`$Group` object has next public methods:
* add()
* get()
* set()
* del()
* get_all()
* get_permissions()
* set_permissions()
* del_permissions_all()

#### false|int add($title : string, $description : string)
Add new group

#### array|array[]|false|mixed get($group : int|int[], $item = false : false|string)
Get group data

#### bool set($data : array, $group : int)
Set group data

#### bool del($group : int|int[])
Delete group

#### array|bool get_all()
Get list of all groups

#### int[]|false get_permissions($group : int)
Get group permissions

#### bool set_permissions($data : array, $group : int)
Set group permissions

#### bool del_permissions_all($group : int)
Delete all permissions of specified group

<a name="triggers" />
###[Up](#) Triggers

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
