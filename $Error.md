`$Error` - is system object, that provides errors processing, instance can be obtained in such way:
```php
<?php
$Error	= \cs\Error::instance();
```

Object may not be created, if configuration constant `CS_ERROR_HANDLER` not defined with value `true`.

### [Methods](#methods) [Properties](#properties)

<a id="methods" />
###[Up](#wrapper) Methods

`$Error` object has next public methods:
* trigger()
* num()
* display()

#### trigger($level : int, $string : null|string)
Is binded as default error handler in object constructor, usually is not called directly.

#### int num()
Get number of occurred errors

#### display()
Displaying of errors, is called by `$Page` object at final stage, usually is not called directly.

<a id="properties" />
###[Up](#wrapper) Properties

`$Error` object has only one public property:

* error

#### error
Boolean flag, is used by functions `errors_on()` and `errors_off()` to control errors processing. Usually there is no need to change this value directly.