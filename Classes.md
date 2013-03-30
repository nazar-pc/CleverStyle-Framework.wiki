Basic classes:
* **Cache** - caching interface
* **Config** - routing, modules defining, and configuration getting/setting
 * **Config\Module_Properties** - class for simplified access to properties of modules configuration
* **Core** - low level system configuration, provides encryption, sending API requests, triggers
* **DB** - Databases interface
 * **DB\Accessor** - abstract class, is used for simplifying work with db
* **Error** - processes occurred errors, supports errors logging
* **h** - interface for html generation
* **Index** - modules execution, blocks generating, automatic generating of menus
* **Key** - generating/getting/setting/checking of keys, keys may be stored with some attached information
* **Language** - multilingual user interface
* **Loader** - stub for unused classes in order to save memory
* **Mail** - mail sending functionality, inherits PHPMailer
* **Page** - resulting page generation
* **Storage** - files storing interface
* **Text** - multilingual user content
* **User** - all work with users/groups/permissions

Supplementary classes:
* **False_class** - is used in some classes for chaining calls
* **PHPMailer** - [PHPMailer](https://github.com/Synchro/PHPMailer) class used for mail sending
* **smtp** - additional class for PHPMailer for SMTP support

**h** class is used as static.

Other classes have corresponding global objects with the same name as class with 2 exceptions:
* for **DB** class corresponding object is called **$db**
* for **Language** class corresponding object is called **$L**