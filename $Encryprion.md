`$Encryption` - is system object, that responses for encryption functionality, instance can be obtained in such way:
```php
<?php
$Encryption	= \cs\Encryption::instance();
```

Object provides encryption and decryption functionality.

### [Methods](#methods)

<a name="methods" />
###[Up](#) Methods

`$Encryption` object has next public methods:
* encrypt()
* decrypt()

#### false|string encrypt($data : string, $key : bool|string)
Is used for encryption of data.

#### false|string decrypt($data : string, $key : bool|string)
Is used for decryption of data.
