`$Session` - is system object, that is responsible for current user session, instance can be obtained in such way:
```php
<?php
$Session	= \cs\Session::instance();
```

### [Methods](#methods) [Triggers](#triggers)

<a name="methods" />
###[Up](#) Methods

`$Session` object has next public methods:
* admin()
* user()
* guest()
* bot()
* get_id()
* get_user()
* get()
* load()
* add()
* del()
* del_all_sessions()
* get_data()
* set_data()
* del_data()

#### bool admin()
Is admin

#### bool user()
Is user

#### bool guest()
Is guest

#### bool bot()
Is bot

#### false|int get_id()
Returns id of current session

#### false|int get_user()
Returns user id of current session

#### false|array get($session_id : false|null|string)
Returns session details by session id

#### int load($session_id = null : false|null|string)
Load session by id and return id of session owner (user), updates last_sign_in, last_ip and last_online information

#### false|string add($user = false : false|int, $delete_current_session = true : bool)
Create the session for the user with specified id

#### bool del($session_id = null : null|string)
Destroying of the session

#### bool del_all_sessions($user = false : false|int)
Deletion of all user sessions

#### false|mixed get_data($item : string, $session_id = null : null|string)
Get data, stored with session

#### bool set_data($item : string, $value : mixed, $session_id = null : null|string)
Store data with session

#### bool del_data($item : string, $session_id = null : null|string)
Delete data, stored with session

<a name="triggers" />
###[Up](#) Triggers

`$Session` object supports next triggers:
* System/Session/init/before
* System/Session/init/before
* System/Session/load
* System/Session/add
* System/Session/del_session/before
* System/Session/del_session/after
* System/Session/del_all_sessions

#### System/Session/init/before
Is triggered before initialization of user session (at object creation)

#### System/Session/init/after
Is triggered after initialization of user session (at object creation)

#### System/Session/load
Event is fired during session loading
```
[
	'session_data' => $session_data
]
```

#### System/Session/add
Event is fired during session addition
```
[
	'session_data' => $session_data
]
```

#### System/Session/del/before
Event is fired before session deletion
```
[
	'id'	=> session_id
]
```

#### System/Session/del/after
Event is fired after session deletion
```
[
	'id'	=> session_id
]
```

#### System/Session/del_all
Event is fired before deleting of all sessions. Parameters array:
```
[
	'id'	=> user_id
]
```
