<a name="up" />
Trigger - special feature of CleverStyle CMS, that allows to change behaviour of some system processes, or react on them.

### [Naming](#naming) [Registration](#registration) [Running](#running) [System triggers](#system-triggers)

General workflow:
* trigger is registered somewhere in code (even several times)
* trigger is runned from another place

<a name="naming" />
###[Up](#up) Triggers naming

All triggers are named like paths in file system (sometimes it corresponds to the page, on which this trigger is called), this allows to determine easily for what purpose by what component of system this trigger is used:

* admin/System/components/plugins/disable
* System/Page/rebuild_cache

Usually, system triggers are stated with *System/*, other components (modules and plugins) similarly starts with component name. Triggers, that are used in admin section are prefixed by *admin*, for api with *api*.

It is a good practice to put into file, that runns trigger such comment section:

	/**
	 * Provides next triggers:<br>
	 *  System/general/languages/load<code>
	 *  [
	 *   'clanguage'		=> <i>clanguage</i><br>
	 *   'clang'			=> <i>clang</i><br>
	 *   'clanguage_en'		=> <i>clanguage_en</i><br>
	 *   'content_language'	=> <i>content_language</i><br>
	 *   'locale'			=> <i>locale</i><br>
	 *  ]</code>
	 */

<a name="registration" />
###[Up](#up) Registration of trigger

Triggers are registered with help of method `Trigger::instance()->register()`. Method accepts 3 parameters: first - trigger name, second - closure, that will be called at trigger running, third - allows to replace already registered closures for specified trigger.

Real example:
```php
<?php
\cs\Trigger::instance()->register(
	'admin/System/components/modules/disable',
	function ($data) {
		if ($data['name'] == basename(__DIR__)) {
			clean_pcache();
		}
	}
);
```
Parameter `$data` in closure is used to put some addition information of context into closure, another real example:
```php
<?php
\cs\Trigger::instance()->register(
	'admin/System/components/modules/install/process',
	function ($data) use ($Core) {
		$Config	= \cs\Config::instance();
		$User	= \cs\User::instance();
		$module		= basename(__DIR__);
		if ($data['name'] != $module || !$User->admin()) {
			return true;
		}
		$Config->module($module)->set(
			[
				'posts_per_page'	=> 10,
				'max_sections'		=> 3,
				'enable_comments'	=> 1
			]
		);
		return true;
	}
);
```
In this case, `$data['name']` contains name of installable module, and module can perform some additional operations when it installs, for example, set default configuration parameters.

<a name="running" />
###[Up](#up) Running of trigger

Triggers running is performed by method `Trigger::instance()->run()`, and it is quite simple too:
```php
<?php
\cs\Trigger::instance()->run('System/Page/rebuild_cache');
```
Trigger with parameter:
```php
<?php
\cs\Trigger::instance()->run_trigger(
	'System/Config/routing_replace',
	[
		'rc'	=> &$rc
	]
);
```
Of course, parameters can be passed by references.

Result of trigger running may be checked:
```php
<?php
if (!\cs\Trigger::instance()->run_trigger(
	'System/User/registration/before',
	[
		'email'	=> $email
	]
)) {
	return false;
}
```
`\cs\Trigget->run()` returns `false` only if closure returns boolean `false`, otherwise `true` will be returned. Also, if there are several closures, that registered to the same trigger, and one of them returns `false` - next closures will not be running.

<a name="system-triggers" />
###[Up](#up) List of system triggers

* System/robots.txt
* admin/System/general/optimization/clean_pcache
* admin/System/components/modules/install/prepare
* admin/System/components/modules/uninstall/prepare
* admin/System/components/modules/default_module/prepare
* admin/System/components/modules/db/prepare
* admin/System/components/modules/storage/prepare
* admin/System/components/modules/enable
* admin/System/components/modules/disable
* admin/System/components/modules/install/process
* admin/System/components/modules/uninstall/process
* admin/System/components/modules/default_module/process
* admin/System/components/modules/db/process
* admin/System/components/modules/storage/process
* admin/System/components/plugins/enable
* admin/System/components/plugins/disable
* admin/System/Menu
* System/profile/info
* System/profile/settings
* System/Config/before_init
* System/Config/after_init
* System/Config/pre_routing_replace
* System/Config/routing_replace
* System/Index/block_render
* System/Index/construct
* System/Index/preload
* System/Index/postload
* System/general/languages/load
* System/Page/pre_display
* System/Page/display
* System/Page/rebuild_cache
* System/Page/external_sign_in_list
* System/User/construct/before
* System/User/construct/after
* System/User/del_all_sessions trigger
* System/User/registration/before
* System/User/registration/after
* System/User/registration/confirmation/before
* System/User/registration/confirmation/after
* System/User/del/before
* System/User/del/after
* System/User/add_bot
* System/User/Group/add
* System/User/Group/del/before
* System/User/Group/del/after
* System/User/get_contacts
* System/User/del_session/before
* System/User/del_session/after

For more details look corresponding classes and source files. It is easy to find any of these triggers by name.
