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
* del_group()
* get_groups_list()
* get_group_data()
* set_group_data()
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