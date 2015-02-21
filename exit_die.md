`exit()` and `die()` constructions terminates execution entirely. Most likely you'll not need to call them at all, but if you do - please, throw `\ExitException` instead.

```php
<?php
throw new \ExitException;
```

Throwing `\ExitException` will allow system to handle that exit nicely, since there can be situations when multiple requests are handled during single script execution.

Following this approach will guarantee good performance and reliability of system operation.
