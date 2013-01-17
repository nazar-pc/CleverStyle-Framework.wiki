*$Config* - is global objects, that responses for system configuration.

This object allow to get configuration of any module/plugin/block, and also general system parameters, configured databases/storages and others.

*$Config* object has next public methods:
* base_url
* apply
* cancel
* save
* reload_languages
* reload_themes
* module

And properties:
* core
* db
* storage
* components
* replace
* routing
* admin_parts
* server
* can_be_admin

#### string base_url()
Method returns string with base url of current mirror. For example:
* http://website.com
* https://website.com
* https://www.website.com

Usually, is used to generate full, non-relative url to some page of site.

#### bool apply()
Is used for applying of system configuration without its saving. This is helpful sometimes, because in case, if changes broke your system - you can clean cache even manually, and restore site workability.

#### bool cancel()
Is used in pair with apply() to cancel applied changes.

#### bool save()
Is used for saving changes in configuration.

#### reload_languages()
Is used by system module, updates list of installed languages.

#### reload_themes()
Is used by system module, updates list of installed themes and their color schemes.

#### \cs\Config\Module_Properties module($module_name)
One of the most useful methods. Allows to store configuration of specified module. Method returns object instance of class *\cs\Config\Module_Properties*.

This class has next public methods:
* get
* set
* db
* storage

#### bool|mixed|mixed[] get($item : string|string[])
Method returns value of stored configuration parameter. If array of parameters is given - associative array of values will be returned. If parameter not found - boolean false will be returned (in case of array - for corresponding parameter).

Also there are simplified way to get single parameter - to get it as property of object:

	global $Config;
	$module_conf	= $Config->module('News');
	$posts_per_page	= $module_conf->get('posts_per_page');
	
	// Next line makes the same as previous, but looks more natural
	$posts_per_page	= $module_conf->posts_per_page;

#### bool set($item : array|string, $value = null : mixed|null)
Available only for administrators, for other user will have no effect!

Opposite to *get* method, is used to store parameters. If *$item* is string - *$value* should contain value of specified parameter. Also, *$item* may be associative array, as it is returned by *get* method, in this case *$value* should be omitted. You are free to store strings, numbers and arrays:

	global $Config;
	$module_conf					= $Config->module('News');
	$module_conf->get('posts_per_page', 10);
	
	// Next line makes the same as previous, but looks more natural
	
	$module_conf->posts_per_page	= 10;
	
	// Set several parameters together
	$module_conf->set(
		'pests_per_page'	=> 10,
		'alow_comments'		=> 1,
		'array_parameter'	=> [1, 2, 3]
	);
#### int db($db_name : string)
Is used to get database index by associated identifier, as it is described in *meta/db.json* section of [Module architecture](https://github.com/nazar-pc/CleverStyle-CMS/wiki/Module-architecture).

	global $Config, $db;
	$users_db_id	= $Config->module('System')->db('users');
	$result    	 	= $db->$users_db_id->q(
		"SELECT `login`
		FROM `[prefix]users`"
	);

#### int storage($storage_name : string)
Is used to get storage index by associated identifier, as it is described in *meta/storage.json* section of [Module architecture](https://github.com/nazar-pc/CleverStyle-CMS/wiki/Module-architecture).

	global $Config, $Storage;
	$users_storage_id   = $Config->module('System')->storage('images');
	$result             = $db->$users_storage_id->file_put_contents('test', 123);

#### core
Property with most general configuration properties.