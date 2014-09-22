Every described below element is optional, even empty directory in `components/modules` will be considered as module. You are free to use only features you need.

### File system structure of module
* admin
	* index.json
	* index.php
	* index_simple.json
	* prepare.php
	* save.php
* api
	* index.json
	* index.php
	* index.{http_method_lowercase}.php
	* prepare.php
* includes
	* css
	* html
	* js
	* map.json
* meta
	* install_db
	* uninstall_db
	* db.json
	* storage.json
	* update
	* update_db
* fs.json
* index.html / index.php
* index.json
* license.html / license.txt
* meta.json
* readme.html / readme.txt
* trigger.php
* versions.json

#### admin/index.json
Describes module routing for administration pages. May have:
* one level

	```json
	[
		"latest_posts",
		"section",
		"post",
		"tag",
		"new_post",
		"edit_post",
		"drafts"
	]
	```

* two levels

	```json
	{
		"general"	: [
			"site_info",
			"system",
			"optimization",
			"appearance",
			"languages",
			"about_server"
		],
		"components"	: [
			"modules",
			"plugins",
			"blocks",
			"databases",
			"storages"
		]
	}
	```

* mixed

	```json
	{
		"blank"		: [],
		"profile"	: [
			"info",
			"settings",
			"registration_confirmation",
			"restore_password_confirmation"
		],
		"robots.txt"	: []
	}
	```

For example, if module name is *System* (real example), then url's will look as following:
* System/admin/general/site_info
* System/admin/general/system
* System/admin/components/plugins

If some part of url is not specified, the first element of corresponding level will be taken. Next url's will open the same page:
* System/admin
* System/admin/general
* System/admin/general/site_info

Similarly:
* System/components
* System/components/modules

Route may be accessed and read/changed through `$Config->route`. This property contains array of route parts without module name and `admin/api` prefix.

If parts are specified, system will try to find corresponding files for each part.
For example, for route
> System/admin/general/site_info

system will try to find and include file `general.php` in the `admin` directory. Then system will try to find and include file `site_info.php` in the `admin/general`.

Both files are optional, and are included after `admin/save.php` file (see below).

#### admin/index.php
Usually is used for simple administration page. It is included after `admin/prepare.php` (see below).

Before including of this file, system checks index.json file and corrects current route if it is not complete
> System/admin

will be changed into
> System/admin/general/site_info

(see second half of `admin/index.json` section above).

#### admin/index_simple.json
CleverStyle CMS allows to use one of two administration modes. One is simple (by default), another is full. Simple mode is used in order to hide some advanced settings from not a very experienced administrator. If `index_simple.json` file is present - it will be used in simple administration mode instead of `index.json`. File syntax and usage is completely the same. It just allows to hide some menu entries.

#### admin/prepare.php
First file of module, which will be called on any administration page. Usually is used to make some preparation procedures.

#### admin/save.php
Usually, it is used to save some changes. This file is included after index.php. If you have changed some field in settings form and click "save", changes will be saved before next form generation, for example in file `general.php` (see `admin/index.json` section above).

#### api/index.json
Completely the same as for `admin/index.json`, but for API.
The only difference if that php files also may have suffixes of http methods like `api/index.{http_method_lowercase}.php`.

#### api/index.php
Usually is used for simple api. It is included after `api/prepare.php` (just like `admin/prepare.php`, see above).

#### api/index.{http_method_lowercase}.php
May be one or several files (like `api/index.get.php`, `api/index.post.php`, `api/index.put.php`, `api/index.delete.php`) that corresponds to request with different http methods. Methods can be standardized or custom, but always lowercase.
Every is included after `api/index.php` only for its http method.

#### api/prepare.php
First file of module, which will be called on any api request. Usually is used to make some preparation procedures. Similarly to `admin/prepare.php`.

#### includes/css includes/html includes/js
CSS/Web Components (Polymer elements)/JS files in these directories will be automatically included on necessary pages of website (including dependencies between components), and compressed (if was chosen in configuration)

#### includes/map.json
Not all CSS/HTML/JS files need to be included on all pages of website. This file allows to specify which files and where should be included.
This file affects compressed version of CSS/HTML/JS files, and naturally accounts components dependencies before inclusion on pages.

Example:
```json
{
	"admin/Blogs"	: [
		"admin.css"
	],
	"Blogs"			: [
		"general.css",
		"general.js",
		"my-component/index.html"
	]
}
```

There is no need to mention `css`, `html` and `js` directories because files location is obvious from extension.

Please, note, that also there is no need to mention css and JS files in `html` directory that are used by Web Components (Polymer elements), since they will be included automatically.

#### meta/install_db
This directory contains subdirectories with files. Subdirectories are called the same as databases are identified in `meta/db.json` file (see below). Files are called correspondingly to the names of database engines, supported by module with extension \*.sql, for example:
* meta/install_db/posts/MySQLi.sql

Files, that corresponds to configured database type, will be called at module installation. It is useful when module works with database, just put SQL with queries, separated by `;` that will initialize tables structure, needed for module operation. It is enough in most cases.

#### meta/uninstall_db
By analogy to `meta/install_db`, but is used to delete database structure of module at its uninstallation.

#### meta/db.json
Contains array with identifiers for databases. If some tables of module can be completely separated, it may be useful to use different identifiers. In such case if you have several configured databases in system (physically separated, or even with different engines, which is more reliable for some data), every identifier may be connected with any existing configured database.

Format of file is simple:
```json
	[
		"keys",
		"users",
		"texts"
	]
```
Index of configured database may be obtained from global object `$Config`. Example for module *System*:
```php
<?php
$Config		= \cs\Config::instance();
$db		= \cs\DB::instance();
$users_db_id	= $Config->module('System')->db('users');
$result		= $db->$users_db_id->q(
	"SELECT `login`
	FROM `[prefix]users`"
);
```
#### meta/storage.json
Contains array with identifiers for storage, similarly to `meta/db.json`. This allows to use different storages for different data.

Index of configured storage may be obtained from system object `$Config`. Example for module *System*:
```php
<?php
$Config			= \cs\Config::instance();
$Storage		= \cs\Storage::instance();
$users_storage_id	= $Config->module('System')->storage('images');
$result			= $Storage->$users_storage_id->file_put_contents('test', 123);
```
#### meta/update
Contains php files with names, that corresponds to versions of module from `versions.json` (see at the end of this article). These files are executed during updating process.

Example of files structure:
* meta/update/1.0.2.php

Where 1.0.2 - module version from `versions.json` file.

#### meta/update_db
Contains sql files with names, that corresponds to versions of module from `versions.json` (see at the end of this article). Queries from these files are executed during updating process after php files.

Example of files structure:
* meta/update_db/posts/1.0.2/MySQLi.sql

Where 1.0.2 - module version from `versions.json` file.

#### fs.json
This file contains paths of all files of module. All paths are relative, relatively to the module directory. This file is used during module updating in order to make this process correct. File is created automatically during module building process.

#### index.json
The same as `admin/index.json`

#### index.php
Usually is used for simple pages. It is included after `prepare.php` (just like `admin/prepare.php`, see below).

#### license.html / license.txt
License file, may be of txt or html format.

#### meta.json
Main description file of module. A little bit extended in comparison with the same file for plugin. This file is required for module building, in order to be able to build module package. Example of meta.json file for module:
```json
{
	"package"		: "System",
	"category"		: "modules",
	"version"		: "0.171",
	"update_from_version"	: "0.171",
	"description"		: "Base system module of CleverStyle CMS",
	"author"		: "Nazar Mokrynskyi",
	"website"		: "cleverstyle.org/cms",
	"license"		: "MIT License",
	"db_support"		: [
		"MySQLi"
	],
	"provide"		: [
		"system"
	],
	"multilingual"		: [
		"interface",
		"content"
	],
	"languages"		: [
		"English",
		"Русский"
	]
}
```

Some properties are not obvious:
* provide - allows to specify a set of features, provided by this module. If other module with such features is installed before - system will not allow to install another one in order to eliminate conflicts of functionality.
* multilingual - just hint, which level of multilingual capabilities is supported by module. Just interface translations, or event multilingual content support.

If this file exists it should have at least next properties:
* package - package name
* category - always *modules* for modules
* version - package version in order to distinguish different versions of the same module
* update_from_version - allows to limit minimal version, that may be updated by this package
* description - short module description in few words
* author - author of the module
* license - license of module

The most complex modules may have more flexible interaction with other components than just providing of some functionality. In such cases two additional properties are used:
* conflict
* require

Also sometimes dependencies are not required, but may extend module functionality - in such cases there is possibility to specify additional non-required dependencies with property:
* optional

##### conflict
Specify plugins and/or modules, that conflicts with this plugin.

Format:
* `"Plugin_name=>1.1"` - means, that module conflicts with component *Plugin_name* with version => 1.1
* `["Plugin_name=>1.1", "Some_module"]` - conflicts with *Plugin_name* with version => 1.1 and any version of *Some_module*

##### require
Specifies plugins and/or modules, that are needed for module workability. Format of parameter the same as for *conflict*.

#### readme.html / readme.txt
Readme file with extended description of module and some other additional information.

#### trigger.php
This file is included on every page, even when module is not installed or enabled. It is used mainly for [triggers registration](https://github.com/nazar-pc/CleverStyle-CMS/wiki/Triggers#wiki-registration), but also may be used for other purposes.

#### versions.json
Contains array of module versions, is used during update process.
