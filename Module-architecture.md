Every described below element is optional, even empty directory in **components/modules** will be considered as module. You are free to use only features you need.

### File system structure of plugin
* admin
	* index.json
	* index.php
	* index_simple.json
	* prepare.php
	* save.php
* api
	* index.json
	* index.php
	* prepare.php
* meta
	* install_db
	* uninstall_db
	* db.json
* fs.json
* index.html / index.php
* index.json
* license.html / license.txt
* meta.json
* readme.html / readme.txt
* trigger.php

#### admin/index.json
Describes module routing for administration pages. May have:
* one level

		[
			"latest_posts",
			"section",
			"post",
			"tag",
			"new_post",
			"edit_post",
			"drafts"
		]	"drafts"
* two levels

		{
			"general"		: [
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
* mixed

		{
			"blank"			: [],
			"profile"		: [
				"info",
				"settings",
				"registration_confirmation",
				"restore_password_confirmation"
			],
			"robots.txt"	: []
		}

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

Route may be accessed and readed/changed through `$Config->route`. This property contains array of route parts without module name and *admin/api* prefix.

#### fs.json
This file contains paths of all files of module. All paths are relative, relatively to the plugin directory. This file is used during plugin updating in order to make this process correct. File is created automatically during plugin building process.

#### index.php
This file is included on every page, if plugin is enabled. Actually, this is the main file of plugin, usually main work is done here.

#### license.html / license.txt
License file, may be of txt or html format.

#### meta.json
Main description file of plugin. This file is required for plugin building, in order to be able to build plugin package. Example of meta.json file for plugin:

	{
		"package"		: "TinyMCE",
		"category"		: "plugins",
		"version"		: "3.5.8-cs1",
		"description"	: "TinyMCE is a platform independent web based Javascript HTML WYSIWYG editor control released as Open Source under LGPL by Moxiecode Systems AB.",
		"author"		: "Moxiecode Systems AB",
		"website"		: "www.tinymce.com",
		"license"		: "GNU Lesser General Public License 2.1",
		"provide"		: [
			"editor",
			"editorh",
			"seditor"
		],
		"multilingual"	: [
			"interface",
			"content"
		],
		"languages"		: [
			"English",
			"Русский",
			"Українська"
		]
	}

Some properties are not obvious:
* provide - allows to specify a set of features, provided by this plugin. If other plugin with such features is installed before - system will not allow to install another one in order to eliminate conflicts of functionality.
* multilingual - just hint, which level of multilingual capabilities is supported by module. Just interface translations, or event multilingual content support.

If this file exists it should have at least next properties:
* package - package name
* category - always *plugins* for plugins
* version - package version in order to distinguish different versions of the same plugin
* description - short plugin description in few words
* author - author of the plugin
* license - license of plugin

The most complex plugins may have more flexible interaction with other components than just providing of some functionality. In such cases two additional properties are used:
* conflict
* require

##### conflict
Specify plugins and/or modules, that conflicts with this plugin.

Format:
* `"Plugin_name=>1.1"` - means, that plugin conflicts with component *Plugin_name* with version => 1.1
* `["Plugin_name=>1.1", "Some_module"]` - conflicts with *Plugin_name* with version => 1.1 and any version of *Some_module*
* `[["Plugin_name", "=>", "1.1"], "Some_module"]` - the same as previous but name, version and condition of first component are specified separately

##### require
Specifies plugins and/or modules, that are needed for plugin workability. Format of parameter the same as for *conflict*.

#### readme.html / readme.txt
Readme file with extended description of plugin and some other additional information.

#### trigger.php
This file is included on every page, even when plugin is not enabled. It is used mainly for triggers registration, but also may be used for other purposes.