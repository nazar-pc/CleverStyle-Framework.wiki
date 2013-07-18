Steps to create the simplest plugin:

1. Create plugin subdirectory in **components/plugins**
2. Create trigger.php inside created directory, this file will be executed on every page
3. Usually, you should check whether this plugin is active or not, for example

	```php
	<?php
	$Config			= \cs\Config::instance();
	/**
	 * Plugin name
	 */
	$plugin_name	= basename(__DIR__);
	/**
	 * List of active plugins
	 */
	$active_lugins	= $Config->components['plugins'];
	/**
	 * Checking, is this plugin active
	 */
	if (in_array($plugin_name, $active_lugins)) {
		//Some work here
	}
	```

4. Go to Administration >> Components >> Plugins
5. Enable plugin
6. Plugin will start to work on page refreshing or opening any another page
7. That's it! You have created plugin for CleverStyle CMS

Usually, plugins are used to subscribe to some system triggers, but you can use them, for example, to collect statistics of visitors. Usage is not limited in any way.

[Short video tutorial](https://www.youtube.com/watch?v=n40WkSF68Ck)