`cs.Event` - is system object, that handles events subscribing and dispatching, instance can be obtained in such way:
```javascript
Event	= window.cs.Event;
```

Object is the same as [$Event](https://github.com/nazar-pc/CleverStyle-CMS/wiki/$Event) object on backend, only `\cs\Event::instance()->` should be replaced by `cs.Event.` in [examples](https://github.com/nazar-pc/CleverStyle-CMS/wiki/Events).

### [Methods](#methods)

<a name="methods" />
###[Up](#) Methods

`Event` object has next public methods:
* on()
* off()
* once()
* fire()

#### bool on(event : string, callback : function)
Subscribing for event. [More details, and example of use](https://github.com/nazar-pc/CleverStyle-CMS/wiki/Events#wiki-subscribing)

#### bool off(event : string, callback : function)
Unsubscribing from event. [More details, and example of use](https://github.com/nazar-pc/CleverStyle-CMS/wiki/Events#wiki-subscribing)

#### bool once(event : string, callback : function)
Subscribing for event for single execution. [More details, and example of use](https://github.com/nazar-pc/CleverStyle-CMS/wiki/Events#wiki-subscribing)

#### bool fire(event : string, callback : function)
Dispatching of event. [More details, and example of use](https://github.com/nazar-pc/CleverStyle-CMS/wiki/Events#wiki-dispatching)
