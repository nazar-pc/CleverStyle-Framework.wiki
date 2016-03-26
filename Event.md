`cs.Event` - is system object, that handles events subscribing and dispatching, instance can be obtained in such way:
```javascript
Event	= window.cs.Event;
```

Object is the similar to [$Event](https://github.com/nazar-pc/CleverStyle-CMS/wiki/$Event) object on backend, see [examples](https://github.com/nazar-pc/CleverStyle-CMS/wiki/Events).

### [Methods](#methods)

<a name="methods" />
###[Up](#) Methods

`Event` object has next public methods:
* on()
* off()
* once()
* fire()

#### on(event : string, callback : function) : cs.Event
Subscribing for event. [More details, and example of use](https://github.com/nazar-pc/CleverStyle-CMS/wiki/Events#wiki-subscribing)
Callback might either return boolean value or Promise object.

#### off(event : string, callback : function) : cs.Event
Unsubscribing from event. [More details, and example of use](https://github.com/nazar-pc/CleverStyle-CMS/wiki/Events#wiki-subscribing)
Callback might either return boolean value or Promise object.

#### once(event : string, callback : function) : cs.Event
Subscribing for event for single execution. [More details, and example of use](https://github.com/nazar-pc/CleverStyle-CMS/wiki/Events#wiki-subscribing)
Callback might either return boolean value or Promise object.

#### fire(event : string, callback : function) : Promise
Dispatching of event. [More details, and example of use](https://github.com/nazar-pc/CleverStyle-CMS/wiki/Events#wiki-dispatching)
Will return Promise object, since event handlers might be asynchronous.
