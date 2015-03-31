`$Event` - is system object, that handles events subscribing and dispatching, instance can be obtained in such way:
```php
<?php
$Event	= \cs\Event::instance();
```

### [Methods](#methods)

<a name="methods" />
###[Up](#) Methods

`$Event` object has next public methods:
* on()
* off()
* once()
* fire()

#### bool on($event : string, $callback : callable)
Subscribing for event. [More details, and example of use](https://github.com/nazar-pc/CleverStyle-CMS/wiki/Events#wiki-subscribing)

#### bool off($event : string, $callback : callable)
Unsubscribing from event. [More details, and example of use](https://github.com/nazar-pc/CleverStyle-CMS/wiki/Events#wiki-subscribing)

#### bool once($event : string, $callback : callable)
Subscribing for event for single execution. [More details, and example of use](https://github.com/nazar-pc/CleverStyle-CMS/wiki/Events#wiki-subscribing)

#### bool fire($event : string, $param1 = null : mixed|null, $_ = null : mixed|null)
Dispatching of event. [More details, and example of use](https://github.com/nazar-pc/CleverStyle-CMS/wiki/Events#wiki-dispatching)
