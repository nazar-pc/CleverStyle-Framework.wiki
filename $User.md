*$User* - is global object, that provides users/groups/permissions manipulating interface.

### [Methods](#methods) [Properties](#properties) [Triggers](#triggers) [\cs\User\Properties class](#properties-class)

<a id="methods" />
###[Up](#wrapper) Methods

*$User* object has next public methods:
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
* username()
* search_users()
* get_user_permission()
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
* deg_group_permissions_all()
* get_permissions_table()
* del_permissions_table()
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

	global $User;
	$login	= $User->login;

#### bool set($item : array|string, $value = null : mixed|null, $user = false : bool|int)
Set data item of specified user, like get() also works with items as properties.
List of possible items may be found in [properties section](#properties) (except *login_hash* and *email_hash* - they changes automatically with *login* and *email* respectively).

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

#### string username($user = false : bool|int)
Get user name or login or email, depending on existing information

#### int[]|bool search_users($search_phrase : string)
Search keyword in login, username and email

#### bool get_user_permission($group : string, $label : string, $user = false : bool|int)
Get permission state for specified user.

Group - usually module name, or module name plus some section. Label - usually page route (without module), id of some item or section + id. Such structure is made for simpler managing of permissions.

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

<a id="properties" />
###[Up](#wrapper) Properties

*$User* object has next public properties:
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

<a id="properties-class" />
###[Up](#wrapper) \cs\User\Properties class

This is abstract class, that is used for simplified access for various information about particular user.

This class has next public methods:
* get()
* set()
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