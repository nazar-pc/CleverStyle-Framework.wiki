`$Route` - is system object, that responses for route processing, instance can be obtained in such way:
 ```php
 $Route = \cs\Route::instance();
 ```

This object allow to get configuration of any module/plugin/block, and also general system parameters, configured databases/storages and others.

### [Methods](#methods) [Properties](#properties) [Triggers](#triggers)

<a name="methods" />
###[Up](#) Methods

`$Route` object has next public method:
* process_route()

#### false|string[] process_route($raw_relative_address : string)
As result returns current route in system in form of array, corrected page address, detects MODULE, that responsible for processing this URL,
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

<a name="properties" />
###[Up](#) Properties

`$Route` object has next public properties (they are not defined directly, but accessed through magic methods):

* mirror_index
* raw_relative_address
* relative_address
* route
* path
* ids

#### mirror_index
Current mirror index in system configuration `$Config->core['url']` and similar cor cookies

#### raw_relative_address
Relative address as it came from URL

#### relative_address
Normalized processed representation of relative address, may differ from raw, should be used in most cases

#### route
Property contains array of current page URL paths. For page *admin/System/general/system* (JSON only for presentation, property returns regular php array):
```json
[
	"general",
	"system"
]
```
Module name and prefix *admin/api* is not accounted.

#### path
Like `route` property, but excludes numerical items

#### ids
Like `route` property, but only includes numerical items (opposite to route_path property)

<a name="triggers" />
###[Up](#) Triggers

*$Route* object supports next triggers:
* System/Route/routing_replace
* System/Route/pre_routing_replace

#### System/Route/routing_replace
This trigger is used by components in order to change current route. Array with one element *rc* is set as parameter for trigger, is contains reference to string of current route. It may be changed by components, for example, to catch request to some page, that actually doesn't exists, and to make some replacements here.

Real example, allows to open module by localized module name in URL:
```php
<?php
\cs\Event::instance()->register(
	'System/Route/routing_replace',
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
#### System/Route/pre_routing_replace
Completely similar to *System/Route/routing_replace*, but executes earlier, and is used for special cases with highest priority.
