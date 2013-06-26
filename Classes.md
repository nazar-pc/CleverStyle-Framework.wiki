### Basic classes:

| namespace\class              | Description                                                                                    |
|------------------------------|------------------------------------------------------------------------------------------------|
| \cs\Cache                    | caching interface                                                                              |
| \cs\Config                   | routing, modules defining, and configuration getting/setting                                   |
| \cs\Config\Module_Properties | class for simplified access to properties of modules configuration                             |
| \cs\Core                     | low level system configuration, provides encryption, sending API requests, triggers            |
| \cs\DB                       | Databases interface                                                                            |
| \cs\DB\Accessor              | abstract class, is used for simplifying work with db                                           |
| \cs\Error                    | processes occurred errors, supports errors logging                                             |
| h                            | interface for html generation (inherits everything from h_internal class)                      |
| \cs\Index                    | modules execution, blocks generating, automatic generating of menus                            |
| \cs\Key                      | generating/getting/setting/checking of keys, keys may be stored with some attached information |
| \cs\Language                 | multilingual user interface                                                                    |
| \cs\Loader                   | stub for unused classes in order to save memory                                                |
| \cs\Mail                     | mail sending functionality, inherits PHPMailer                                                 |
| \cs\Page                     | resulting page generation                                                                      |
| \cs\Storage                  | files storing interface                                                                        |
| \cs\Text                     | multilingual user content                                                                      |
| \cs\User                     | all work with users/groups/permissions                                                         |
| \cs\User\Properties          | simplified access to user data                                                                 |

### Supplementary classes:

| Class                        | Description                                                                                    |
|------------------------------|------------------------------------------------------------------------------------------------|
| \cs\False_class              | is used in some classes for chaining calls                                                     |
| PHPMailer                    | [PHPMailer](https://github.com/Synchro/PHPMailer) class used for mail sending                  |
| smtp                         | additional class for PHPMailer for SMTP support                                                |

**h** class is used as static.

Other classes have corresponding global objects with the same name as class with 2 exceptions:
* for **DB** class corresponding object is called **$db**
* for **Language** class corresponding object is called **$L**