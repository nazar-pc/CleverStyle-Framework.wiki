`$Encryption` - is system object, that responses for encription functionality, instance can be obtained in such way:
```php
<?php
$Encryption	= \cs\Encryption::instance();
```

Object provides encryption and decryption functionality.

### [Methods](#methods)

<a id="methods" />
###[Up](#wrapper) Methods

`$Encryption` object has next public methods:
* encrypt()
* decrypt()

#### bool|string encrypt($data : string, $key : bool|string)
Is used for encryption of data.

#### bool|string decrypt($data : string, $key : bool|string)
Is used for decryption of data.