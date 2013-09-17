`$User` - is system object, that provides users/groups/permissions manipulating interface, instance can be obtained in such way:
```php
<?php
$User	= \cs\User::instance();
```

### [Methods](#methods) [Properties](#properties) [Triggers](#triggers) [\cs\User\Properties class](#properties-class)

<a id="methods" />
###[Up](#wrapper) Methods

`$User` object has next public methods:
* get()
* set()
* get_data()
* set_data()
* del_data()
* admin()
* user()
* guest()
* bot()
* system()
* get_id()
* avatar()
* username()
* search_users()
* get_user_permission()
* set_user_permission()
* del_user_permission()
* get_user_permissions()
* del_user_permissions_all()
* get_user_groups()
* set_user_groups()
* add_group()
* get_group()
* set_group()
* del_group()
* get_groups_list()
* get_group_permissions()
* set_group_permissions()
* del_group_permissions_all()
* get_permissions_table()
* add_permission()
* get_permission()
* set_permission()
* del_permission()
* get_session()
* get_session_user()
* add_session()
* del_session()
* del_all_sessions()
* get_session_data()
* set_session_data()
* del_session_data()
* login_attempts()
* login_result()
* registration()
* registration_confirmation()
* registration_cancel()
* restore_password()
* restore_password_confirmation()
* del_user()
* add_bot()
* set_bot()
* del_bot()
* get_users_columns()
* dnt()
* get_contacts()

#### bool|string|mixed[]|cs\User\Properties get($item : string|string[], $user = false : bool|int)
Get data item of specified user. If `$item` is integer - instance of `cs\User\Properties` will be returned.
List of possible item may be found in [properties section](#properties).

Also there is simplified way to get item - to get it as property of object:
```php
<?php
$User	= \cs\User::instance();
$login	= $User->login;
```

#### bool set($item : array|string, $value = null : mixed|null, $user = false : bool|int)
Set data item of specified user, like get() also works with items as properties.
List of possible items may be found in [properties section](#properties) (except `login_hash` and `email_hash` - they changes automatically with `login` and `email` respectively).
```php
<?php
$User		= \cs\User::instance();
$User->about	= 'Some about info';
```

#### bool|string|mixed[] get_data($item : string|string[], $user = false : bool|int)
Getting additional data item(s) of specified user

#### bool set_data($item : array|string, $value = null : mixed|null, $user = false : bool|int)
Setting additional data item(s) of specified user

#### bool del_data($item : string|string[], $user = false : bool|int)
Deletion of additional data item(s) of specified user

#### bool admin()
Is admin

#### bool user()
Is user

#### bool guest()
Is guest

#### bool bot()
Is bot

#### bool system()
Is system

#### bool|int get_id($login_hash : string)
Get user id by login or email hash (sha224) (hash from lowercase string)

#### string avatar($size = null : int|null, $user = false : bool|int)
Get user avatar, if no one present - uses Gravatar

#### string username($user = false : bool|int)
Get user name or login or email, depending on existing information

#### int[]|bool search_users($search_phrase : string)
Search keyword in login, username and email

#### bool get_user_permission($group : string, $label : string, $user = false : bool|int)
Get permission state for specified user.

Group - usually module name, or module name plus some section. Label - usually page route (without module), id of some item or section + id. Such structure is made for simpler managing of permissions.

#### bool set_user_permission($group : string, $label : string, $value : int, $user = false : bool|int)
Set permission state for specified user.

#### bool del_user_permission($group : string, $label : string, $user = false : bool|int)
Delete permission state for specified user.

#### array|bool get_user_permissions($user : false : bool|int)
Get array of all permissions states for specified user

#### bool set_user_permissions($data : array, $user = false : bool|int)
Set user's permissions according to the given array

#### bool del_user_permissions_all($user = false : bool)
Delete all user's permissions

#### array|bool get_user_groups($user = false : bool|int)
Get user groups

#### bool set_user_groups($data : array, $user : bool|int)
Set user groups

#### bool|int add_group($title : string, $description : string)
Add new group

#### array|bool|mixed get_group($group : int, $item = false : bool|string)
Get group data

#### bool set_group($data : array, $group : int)
Set group data

#### bool del_group($group : int)
Delete group

#### array|bool get_groups_list()
Get list of all groups

#### array get_group_permissions($group : int)
Get group permissions

#### bool set_group_permissions($data : array, $group : int)
Set group permissions

#### bool del_group_permissions_all($group : int)
Delete all permissions of specified group

#### array get_permissions_table()
Returns array of all permissions grouped by permissions groups

#### bool|int add_permission($group : string, $label : string)
Add permission

#### array|bool get_permission($id = null : int|null, $group = null : null|string, $label = null : null|string, $condition = 'and' : string)
Get permission data

#### bool set_permission($id : int, $group : string, $label : string)
Set permission

#### bool del_permission($id : int|int[])
Deletion of permission or array of permissions

#### bool|string get_session()
Returns current session id

#### int get_session_user($session_id : null|string)
Find the session by id as applies it, and return id of owner (user), updates last_login, last_ip and last_online information

#### bool add_session($user : int, $delete_current_session = true : bool)
Create the session for the user with specified id

#### bool del_session($session_id = null : null|string)
Destroying of the session

#### bool del_all_sessions($user = false : bool|int)
Deletion of all user sessions

#### bool|mixed get_session_data($item : string, $session_id = null : null|string)
Get data, stored with session

#### bool set_session_data($item : string, $value : mixed, $session_id = null : null|string)
Store data with session

#### bool del_session_data($item : string, $session_id = null : null|string)
Delete data, stored with session

#### int login_attempts($login_hash = false : bool|string)
Check number of login attempts (is used by system)

#### login_result ($result : bool, $login_hash = false : bool|string)
Process login result (is used by system)

#### array|bool|string registration($email : string, $confirmation = true : bool, $autologin = true : bool)
User registration

#### array|bool registration_confirmation($reg_key : string)
Confirmation of registration process

#### registration_cancel()
Canceling of bad/failed registration

#### bool|string restore_password($user : int)
Restoring of password

#### array|bool restore_password_confirmation($key : string)
Confirmation of password restoring process

#### del_user($user : int|int[])
Delete specified user or array of users

#### bool|int add_bot($name : string, $user_agent : string, $ip : string)
Add bot

#### bool set_bot($id : int, $name : string, $user_agent : string, $ip : string)
Set bot

#### del_bot($bot : int|int[])
Delete specified bot or array of bots

#### array get_users_columns()
Returns array of users columns, available for getting of data

#### bool dnt()
Do not track checking

#### int[] get_contacts ($user = false : bool|int)
Returns array of user id, that are associated as contacts

<a id="properties" />
###[Up](#wrapper) Properties

`$User` object has next public properties:
* id
* login
* login_hash
* username
* password_hash
* email
* email_hash
* language
* theme
* timezone
* reg_date
* reg_ip
* reg_key
* status
* block_until
* last_login
* last_ip
* last_online
* gender
* birthday
* avatar
* website
* skype
* about
* user_agent
* ip
* forwarded_for
* client_ip

All properties are accessed through "magic" methods. Every property have PhpDoc section, so, type and format you can see there. All properties have simple scalar values.

<a id="triggers" />
###[Up](#wrapper) Triggers

`$User` object supports next triggers:
* System/User/construct/before
* System/User/construct/after
* System/User/registration/before
* System/User/registration/after
* System/User/registration/confirmation/before
* System/User/registration/confirmation/after
* System/User/del_user/before
* System/User/del_user/after
* System/User/add_bot
* System/User/add_group
* System/User/del_group/before
* System/User/del_group/after
* System/User/get_contacts
* System/User/del_session/before
* System/User/del_session/after
* System/User/del_all_sessions

#### System/User/construct/before
Trigger is running at the beginning of constructor

#### System/User/construct/after
Trigger is running at the end of constructor

#### System/User/registration/before
Is running before registration, `return false` stops and cancels registration process. Parameters array:

	[
		'email'	=> email
	]

#### System/User/registration/after
Is running after registration, `return false` stops and cancels registration process. Parameters array:

	[
		'id'	=> user_id
	]

#### System/User/registration/confirmation/before
Is running before registration confirmation, `return false` stops and cancels registration process. Parameters array:

	[
		'reg_key'	=> reg_key
	]

#### System/User/registration/confirmation/after
Is running after registration confirmation, `return false` stops and cancels registration process. Parameters array:

	[
		'id'	=> user_id
	]

#### System/User/del_user/before
Is running before user (and bot) deletion. Parameters array:

	[
		'id'	=> user_id	//id or array of ids
	]

#### System/User/del_user/after
Is running after user (and bot) deletion. Parameters array:

	[
		'id'	=> user_id	//id or array of ids
	]

#### System/User/add_bot
Is running after successful bot addition. Parameters array:

	[
		'id'	=> bot_id
	]

#### System/User/add_group
Is running after successful group addition. Parameters array:

	[
		'id'	=> group_id
	]

#### System/User/del_group/before
Is running before group deletion. Parameters array:

	[
		'id'	=> group_id
	]

#### System/User/del_group/after
Is running after group deletion. Parameters array:

	[
		'id'	=> group_id
	]

#### System/User/get_contacts
Trigger is used by modules in order to determine contacts (friends) of specified user. Parameters array:

	[
		'id'		=> user_id,
		'contacts'	=> &$contacts	//Array of user id
	]

`&$contacts` parameter contains list of unique users ids.

#### System/User/del_session/before
Trigger is running before session deletion

#### System/User/del_session/after
Trigger is running after session deletion

#### System/User/del_all_sessions
Trigger is running before deleting of all sessions. Parameters array:

	[
		'id'	=> user_id
	]

<a id="properties-class" />
###[Up](#wrapper) \cs\User\Properties class

This is abstract class, that is used for simplified access for various information about particular user.

This class has next public methods:
* get()
* set()
* avatar()
* username()
* get_data()
* set_data()
* del_data()

All methods are similar to the same [methods of User class](#methods), except they do not require/support specifying of user id.

This class has next public properties:
* id
* login
* login_hash
* username
* password_hash
* email
* email_hash
* language
* theme
* timezone
* reg_date
* reg_ip
* reg_key
* status
* block_until
* last_login
* last_ip
* last_online
* gender
* birthday
* avatar
* website
* skype
* about
* user_agent
* ip
* forwarded_for
* client_ip

All properties are accessed through "magic" methods. Every property have PhpDoc section, so, type and format you can see there. All properties have simple scalar values.