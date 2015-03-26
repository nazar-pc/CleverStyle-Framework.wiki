<a name="up" />
Event - special feature of CleverStyle CMS, that allows to change behaviour of some system processes or react on them.

### [Naming](#naming) [Registration](#registration) [Running](#running) [System events](#system-events)

General workflow:
* someone subscribe for event somewhere in code (even several times)
* event is dispatched from another place

NOTE: all examples will be shown for backend `\cs\Event` class, but are the same for frontend `cs.Event` object.

<a name="naming" />
###[Up](#up) Events naming

All events are named like paths in file system (sometimes it corresponds to the page, on which this event is called), this allows to determine easily for what purpose by what component of system this event is used:

* admin/System/components/plugins/disable
* System/Page/rebuild_cache

Usually, system events are stated with *System/*, other components (modules and plugins) similarly starts with component name. Events, that are used in admin section are prefixed by *admin*, for api with *api*.

It is a good practice to put into file, that runs event such comment section:
```
/**
 * Provides next events:<br>
 *  System/general/languages/load([
 *   'clanguage'		=> <i>clanguage</i><br>
 *   'clang'			=> <i>clang</i><br>
 *   'clanguage_en'		=> <i>clanguage_en</i><br>
 *   'content_language'	=> <i>content_language</i><br>
 *   'locale'			=> <i>locale</i><br>
 *  ])
 */
```
<a name="subscribing" />
###[Up](#up) Subscribing for event

Events are registered with help of method `Event::instance()->on()`. Method accepts 2 arguments: first - event name, second - callback, that will be called at event dispatching.

Example:
```php
<?php
\cs\Event::instance()->on(
	'admin/System/components/modules/disable',
	function ($data) {
		if ($data['name'] == basename(__DIR__)) {
			clean_pcache();
		}
	}
);
```
Parameter `$data` in callback is used to put some addition information of context into callback.
In this case, `$data['name']` contains name of installable module, and module can perform some additional operations when it installs, for example, set default configuration parameters.

###[Up](#up) Unsubscribing from event
Sometimes it may be necessary to unsubscribe from event, this can be done with `::off()` method:
Example:
```php
<?php
$callback = function () {};
$Event    = \cs\Event::instance();
$Event->on('Module/event', $callback);
$Event->off('Module/event', $callback);
// Or, alternatively unsubscribe all callbacks from event
$Event->off('Module/event');
```

###[Up](#up) One-time subscribing for event
Sometimes it may be useful to unsubscribe from event right after first dispatching, it is possible with method `::once()`:
```php
<?php
\cs\Event::instance()->once('Module/event', $callback);
```

<a name="dispatching" />
###[Up](#up) Dispatching of event

Events dispatching is performed by method `Event::instance()->fire()`, and it is quite simple too:
```php
<?php
\cs\Event::instance()->fire('System/Page/rebuild_cache');
```
Event with parameter:
```php
<?php
\cs\Event::instance()->fire(
	'System/Route/routing_replace',
	[
		'rc'	=> &$rc
	]
);
```

Result of event dispatching may be checked:
```php
<?php
if (!\cs\Event::instance()->fire(
	'System/User/registration/before',
	[
		'email'	=> $email
	]
)) {
	return false;
}
```
`\cs\Event->fire()` returns `false` only if callback returns boolean `false`, otherwise `true` will be returned. Also, if there are several callbacks, that registered to the same event, and one of them returns `false` - next callbacks will not be executed.

<a name="system-events" />
###[Up](#up) List of system events

* System/robots.txt
* admin/System/general/optimization/clean_pcache
* admin/System/components/modules/install/prepare
* admin/System/components/modules/uninstall/prepare
* admin/System/components/modules/default_module/prepare
* admin/System/components/modules/db/prepare
* admin/System/components/modules/storage/prepare
* admin/System/components/modules/update/prepare
* admin/System/components/modules/update_system/prepare
* admin/System/components/modules/enable/prepare
* admin/System/components/modules/disable/prepare
* admin/System/components/modules/update/process/before
* admin/System/components/modules/update/process/after
* admin/System/components/modules/update_system/process/before
* admin/System/components/modules/update_system/process/after
* admin/System/components/modules/enable/process
* admin/System/components/modules/disable/process
* admin/System/components/modules/install/process
* admin/System/components/modules/uninstall/process
* admin/System/components/modules/default_module/process
* admin/System/components/modules/db/process
* admin/System/components/modules/storage/process
* admin/System/components/plugins/update/prepare
* admin/System/components/plugins/enable/prepare
* admin/System/components/plugins/disable/prepare
* admin/System/components/plugins/enable/process
* admin/System/components/plugins/disable/process
* admin/System/components/plugins/update/process/before
* admin/System/components/plugins/update/process/before
* admin/System/Menu
* System/profile/info
* System/profile/settings
* System/Config/init/before
* System/Config/init/after
* System/Route/pre_routing_replace
* System/Route/routing_replace
* System/Index/block_render
* System/Index/construct
* System/Index/preload
* System/Index/postload
* System/general/languages/load
* System/Page/pre_display
* System/Page/display
* System/Page/rebuild_cache
* System/Page/external_sign_in_list
* System/Session/init/before
* System/Session/init/before
* System/Session/del_session/before
* System/Session/del_session/after
* System/Session/del_all_sessions
* System/User/construct/before
* System/User/construct/after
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

For more details look corresponding classes and source files. It is easy to find any of these events by name.
