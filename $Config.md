`$Config` - is system object, that responses for system configuration, instance can be obtained in such way:
 ```php
 $Config	= \cs\Config::instance();
 ```

This object allow to get configuration of any module/plugin/block, and also general system parameters, configured databases/storages and others.

### [Methods](#methods) [Properties](#properties) [Triggers](#triggers) [\cs\Config\Module_Properties class](#module-properties-class)

<a name="methods" />
###[Up](#) Methods

`$Config` object has next public methods:
* base_url()
* core_url()
* process_route()
* apply()
* cancel()
* save()
* reload_languages()
* update_clangs()
* reload_themes()
* module()

#### string base_url()
Method returns string with base url of current mirror. For example:
* http://website.com
* https://website.com
* https://www.website.com

Usually, is used to generate full, non-relative url to some page of site.

#### string core_url()
Similar to base_url(), but returns url of main mirror, not current.

#### bool|string[] process_route($raw_relative_address : string)
As result returns current route in system in form of array, corrected page address, detects MODULE, that responsible for processing this url,
whether this is API call, ADMIN page, or HOME page

Example of returned data:
```json
{
	"route"			: ["general"],
	"relative_address"	: "admin\/System\/general",
	"ADMIN"			: true,
	"API"			: false,
	"MODULE"		: "System",
	"HOME"			: false
}
```

#### bool apply()
Is used for applying of system configuration without its saving. This is helpful sometimes, because in case, if changes broke your system - you can clean cache even manually, and restore site workability.

#### bool cancel()
Is used in pair with apply() to cancel applied changes.

#### bool save()
Is used for saving changes in configuration.

#### reload_languages()
Is used by system module, updates list of installed languages.

#### array update_clangs()
Load and save clangs of all languages in cache for multilingual functionality. Used by system

#### reload_themes()
Is used by system module, updates list of installed themes and their color schemes.

#### \cs\Config\Module_Properties module($module_name : string)
One of the most useful methods. Allows to store configuration of specified module. Method returns object instance of class `\cs\Config\Module_Properties`.

<a name="properties" />
###[Up](#) Properties

`$Config` object has next public properties (they are not defined directly, but accessed through magic methods):

* core *
* db *
* storage *
* components *
* replace *
* routing *
* route
* server
* can_be_admin

\* these properties are writable for administrators and read-only for others

#### core
Property with most general configuration properties. Example for newly installed system (JSON only for presentation, property returns regular php array):
```json
{
	"name": "CleverStyle test",
	"url": "http:\/\/cs.test",
	"keywords": "CleverStyle, test",
	"description": "CleverStyle test",
	"admin_email": "admin@cs.test",
	"admin_phone": "",
	"closed_title": "Site closed",
	"closed_text": "<p>Site closed for maintenance<\/p>",
	"site_mode": "1",
	"title_delimiter": "|",
	"title_reverse": "0",
	"show_db_queries": "1",
	"show_cookies": "1",
	"gzip_compression": "1",
	"cache_compress_js_css": "1",
	"put_js_after_body": "1",
	"theme": "CleverStyle",
	"allow_change_theme": "0",
	"themes": [
	"CleverStyle"
	],
	"color_schemes": {
	"CleverStyle": [
		"Green (default)",
		"Green (strict)"
	]
	},
	"color_scheme": "Green (strict)",
	"language": "English",
	"allow_change_language": "0",
	"multilingual": "0",
	"db_balance": "0",
	"maindb_for_write": "0",
	"active_languages": [
		"English",
		"Русский"
	],
	"cookie_domain": "cs.test",
	"cookie_path": "\/",
	"mirrors_url": [

	],
	"mirrors_cookie_domain": [

	],
	"mirrors_cookie_path": [

	],
	"languages": [
		"English",
		"Русский"
	],
	"inserts_limit": "1000",
	"key_expire": "120",
	"session_expire": "2592000",
	"update_ratio": "75",
	"login_attempts_block_count": "0",
	"login_attempts_block_time": "5",
	"cookie_prefix": "",
	"timezone": "UTC",
	"password_min_length": "4",
	"password_min_strength": "0",
	"smtp": "0",
	"smtp_host": "",
	"smtp_port": "",
	"smtp_secure": "",
	"smtp_auth": "0",
	"smtp_user": "",
	"smtp_password": "",
	"mail_from_name": "Administrator of CleverStyle test",
	"allow_user_registration": "1",
	"require_registration_confirmation": "1",
	"autologin_after_registration": "1",
	"registration_confirmation_time": "1",
	"mail_signature": "",
	"mail_from": "admin@cs.test",
	"rules": "<p>Site rules<\/p>",
	"show_tooltips": "1",
	"online_time": "300",
	"remember_user_ip": "0",
	"ip_black_list": [

	],
	"ip_admin_list_only": "0",
	"ip_admin_list": [

	],
	"simple_admin_mode": "1",
	"cookie_sync": "1",
	"default_module": "System",
	"footer_text": "",
	"show_footer_info": "1",
	"og_support": "1"
}
```
Most of properties should be understandable from names, some properties are used by system only.

#### db
Property, that stores configuration of databases, except the main database, parameters of which are written in configuration file. Structure of this property is following (JSON only for presentation, property returns regular php array):
```json
{
	"0": {
		"mirrors": [
			{
				"mirror": "0",
				"host": "localhost",
				"type": "MySQL",
				"prefix": "prefix_",
				"name": "CleverStyle",
				"user": "CleverStyle",
				"password": "1111",
				"charset": "utf8",
				"mirrors": [

				]
			}
		]
	},
	"2": {
		"mirrors": [

		],
		"host": "localhost",
		"type": "MySQL",
		"prefix": "prefix_",
		"name": "CS3",
		"user": "CS3",
		"password": "CS3",
		"charset": "utf8",
		"mirror": "-1"
	},
	"3": {
		"mirrors": [
			{
				"mirror": "3",
				"host": "localhost",
				"type": "MySQL",
				"prefix": "prefix_",
				"name": "CS2-mirror",
				"user": "CS2-mirror",
				"password": "CS2-mirror",
				"charset": "utf8",
				"mirrors": [

				]
			},
			{
				"mirror": "3",
				"host": "localhost",
				"type": "MySQL",
				"prefix": "prefix_",
				"name": "CS2-mirror2",
				"user": "CS2-mirror2",
				"password": "CS2-mirror2",
				"charset": "utf8",
				"mirrors": [

				]
			}
		],
		"host": "localhost",
		"type": "MySQL",
		"prefix": "prefix_",
		"name": "CS2",
		"user": "CS2",
		"password": "CS2",
		"charset": "utf8"
	}
}
```
#### storage
Property, that stores configuration of storages, except the main storage, parameters of which are written in configuration file. Structure of this property is following (JSON only for presentation, property returns regular php array):
```json
{
	"0": "0",
	"1": {
		"host": "cscms.org",
		"connection": "HTTP",
		"user": "CleverStyle",
		"password": "CleverStyle",
		"url": "http:\/\/cscms.org"
	}
}
```
#### components
Internal structure of components parameters (JSON only for presentation, property returns regular php array):
```json
{
	"modules": {
		"Blogs": {
			"active": 1,
			"db": {
				"posts": "0",
				"comments": "0"
			},
			"storage": [

			],
			"data": {
				"posts_per_page": "2",
				"max_sections": "3",
				"enable_comments": "1"
			}
		},
		"Cron": {
			"active": 0,
			"db": [

			],
			"storage": [

			]
		},
		"Static_pages": {
			"active": 1,
			"db": {
				"pages": "0",
				"texts": "0"
			}
		},
		"System": {
			"active": 1,
			"db": {
				"keys": "0",
				"users": "0",
				"texts": "0"
			}
		},
		"Test": {
			"active": 1,
			"db": [

			],
			"storage": [

			]
		}
	},
	"plugins": [
		"TinyMCE"
	],
	"blocks": [
		{
			"position": "top",
			"type": "html",
			"index": "7625906",
			"title": "Testing title",
			"active": 0,
			"template": "default.html",
			"start": 1337627340,
			"expire": 0,
			"update": 3600,
			"content": "<p>Testing content<\/p>"
		},
		{
			"position": "left",
			"type": "html",
			"index": "7624258",
			"title": "Testing left",
			"active": "1",
			"template": "default.html",
			"start": 1337624220,
			"expire": 0,
			"update": 3600,
			"content": "<p>Testing content left<\/p>"
		}
	]
}
```
#### replace
Property stores replacing rules, that are used to replace text on pages (JSON only for presentation, property returns regular php array):
```json
{
	"in": [
		"Test",
		"Hello"
	],
	"out": [
		"Text",
		"Goodbye"
	]
}
```
#### routing
Property store routs replacing rules, they are applied to current rule on every pages once (JSON only for presentation, property returns regular php array):
```json
{
	"in": [
		"Administration",
		"sys"
	],
	"out": [
		"admin",
		"System"
	]
}
```
#### route
Property contains array of current page url paths. For page *admin/System/general/system* (JSON only for presentation, property returns regular php array):
```json
[
	"general",
	"system"
]
```
Module name and prefix *admin/api* is not accounted.

#### server
Property contains array with information about type of protocol (http/https), host, url of page without modifications, referer, and some others (JSON only for presentation, property returns regular php array):
```json
{
	"raw_relative_address": "admin\/System\/general\/system",
	"host": "cscms.org",
	"relative_address": "admin\/System\/general\/system",
	"protocol": "http",
	"base_url": "http:\/\/cscms.org",
	"mirrors": {
	"count": 1,
	"http": [
		"cscms.org"
	],
	"https": [

	]
	},
	"referer": {
		"url": "",
		"host": "",
		"protocol": "",
		"local": false
	},
	"ajax": false,
	"mirror_index": -1
}
```
*ajax* - true, when page was opened through AJAX.

*referer.local* - if page referer was from current web site mirrors.

*mirror_index* - index in system configuration, not in $Page->server['mirrors']. If *-1* - current domain is not mirror, but the main domain.

#### can_be_admin
Property is used by system, if false - user can't be admin, because it is restricted by configuration (by IP or in some other way).

<a name="triggers" />
###[Up](#) Triggers

*$Config* object supports next triggers:
* System/Config/routing_replace
* System/Config/pre_routing_replace

#### System/Config/routing_replace
This trigger is used by components in order to change current route. Array with one element *rc* is set as parameter for trigger, is contains reference to string of current route. It may be changed by components, for example, to catch request to some page, that actually doesn't exists, and to make some replacements here.

Real example, allows to open module by localized module name in url:
```php
<?php
\cs\Trigger::instance()->register(
	'System/Config/routing_replace',
	function ($data) {
		$L	= \cs\Language::instance();
		$module	= basename(__DIR__);
		$rc	= explode('/', $data['rc']);
		if ($rc[0] == $L->$module) {
			$rc[0]		= $module;
			$data['rc']	= implode('/', $rc);
		}
	}
);
```
#### System/Config/pre_routing_replace
Completely similar to *System/Config/routing_replace*, but executes earlier, and is used for special cases with highest priority.

<a name="module-properties-class" />
###[Up](#) \cs\Config\Module_Properties class

This class has next public methods:
* get()
* set()
* db()
* storage()
* active()

#### bool|mixed|mixed[] get($item : string|string[])
Method returns value of stored configuration parameter. If array of parameters is given - associative array of values will be returned. If parameter not found - boolean false will be returned (in case of array - for corresponding parameter).

Also there is simplified way to get single parameter - to get it as property of object:
```php
<?php
$Config		= \cs\Config::instance();
$module_conf	= $Config->module('News');
$posts_per_page	= $module_conf->get('posts_per_page');

// Next line makes the same as previous, but looks more natural
$posts_per_page	= $module_conf->posts_per_page;
```
#### bool set($item : array|string, $value = null : mixed|null)
Available only for administrators, for other user will have no effect!

Opposite to `::get()` method, is used to store parameters. If `$item` is string - `$value` should contain value of specified parameter. Also, `$item` may be associative array, as it is returned by `::get()` method, in this case `$value` should be omitted. You are free to store strings, numbers and arrays:
```php
<?php
$Config				= \cs\Config::instance();
$module_conf			= $Config->module('News');
$module_conf->get('posts_per_page', 10);

// Next line makes the same as previous, but looks more natural

$module_conf->posts_per_page	= 10;

// Set several parameters at once
$module_conf->set(
	'pests_per_page'	=> 10,
	'alow_comments'		=> 1,
	'array_parameter'	=> [1, 2, 3]
);
```
#### int db($db_name : string)
Is used to get database index by associated identifier, as it is described in *meta/db.json* section of [Module architecture](https://github.com/nazar-pc/CleverStyle-CMS/wiki/Module-architecture).
```php
<?php
$Config		= \cs\Config::instance();
$db		= \cs\DB::instance();
$users_db_id	= $Config->module('System')->db('users');
$result    	= $db->$users_db_id->q(
	"SELECT `login`
	FROM `[prefix]users`"
);
```
#### int storage($storage_name : string)
Is used to get storage index by associated identifier, as it is described in *meta/storage.json* section of [Module architecture](https://github.com/nazar-pc/CleverStyle-CMS/wiki/Module-architecture).
```php
<?php
$Config			= \cs\Config::instance();
$Storage		= \cs\Storage::instance();
$users_storage_id	= $Config->module('System')->storage('images');
$result			= $db->$users_storage_id->file_put_contents('test', 123);
```
#### bool active()
Returns boolean `true` if module active, and `false` otherwise
