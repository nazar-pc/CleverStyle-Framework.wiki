Trigger - special feature of CleverStyle CMS, that allows to change behaviour of some system processes, or react on them.

General workflow:
* trigger is registered somewhere in code (even several times)
* trigger is runned from another place

### Triggers naming

All triggers are named like paths in file system, this allows to determine easily for what purpose by what component of system this trigger is used:

* admin/System/components/plugins/disable
* System/Page/get_header_info

Usually, system triggers are stated with *System/*, other components (modules and plugins) similarly starts with component name. Triggers, that are used in admin section are prefixed by *admin*, for api with *api*

### Registering of trigger

Triggers are registered with help of method *$Core->register_trigger()*. Method accepts 2 parameters: first - trigger name, second - closure, that will be called at trigger running.

Real example:

	global $Core;
	$Core->register_trigger(
		'admin/System/components/modules/disable',
		function ($data) {
			if ($data['name'] == basename(__DIR__)) {
				clean_pcache();
			}
		}
	);

Parameter *$data* in closure is used to put some addition information of context into closure, another real example:

	global $Core;
	$Core->register_trigger(
		'admin/System/components/modules/install/process',
		function ($data) use ($Core) {
			global $User, $Config;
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

In this case, *$data['name']* contains name of installable module, and module can perform some additional operations when it installs, for example, set default configuration parameters.

### Running of trigger

Triggers running is performed by method *$Core->run_trigger()*, and it is quite simple too:

	global $Core;
	$Core->run_trigger('System/Page/get_header_info');

Trigger with parameter:

	global $Core;
	$Core->run_trigger(
		'System/Config/routing_replace',
		[
			'rc'	=> &$rc
		]
	);

Of course, parameters can be passed by references.

Result of trigger running may be checked:

	if (!$Core->run_trigger(
		'System/User/registration/before',
		[
			'email'	=> $email
		]
	)) {
		return false;
	}

*$Core->run_trigger()* returns *false* only if closure returns boolean *false*, otherwise *true* will be returned. Also, if there are several closures, that registered to the same trigger, and one of them returns *false* - next closures will not be runned.