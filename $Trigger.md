`$Trigger` - is system object, that responses for triggers registering and running, instance can be obtained in such way:
```php
<?php
$Trigger	= \cs\Trigger::instance();
```

### [Methods](#methods)

<a id="methods" />
###[Up](#wrapper) Methods

`$Trigger` object has next public methods:
* register()
* run()

#### bool register($trigger : string, $closure : Closure, $replace = false : bool)
Registration of trigger. [More details, and example of use](https://github.com/nazar-pc/CleverStyle-CMS/wiki/Triggers#wiki-registration)

#### bool run($trigger : string, $data = null : mixed)
Running of trigger. [More details, and example of use](https://github.com/nazar-pc/CleverStyle-CMS/wiki/Triggers#wiki-running)