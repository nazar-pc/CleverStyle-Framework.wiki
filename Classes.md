### Basic classes:

| namespace\class              | Description                                                                                                            |
|------------------------------|------------------------------------------------------------------------------------------------------------------------|
| \cs\_SERVER                  | class is used to wrap `$_SERVER` superglobal variable                                                                  |
| \cs\Cache                    | caching interface                                                                                                      |
| \cs\Cache\Prefix             | class is used for simplified work with cache, when using common prefix                                                 |
| \cs\Config                   | routing, modules defining, and configuration getting/setting                                                           |
| \cs\Config\Module_Properties | class for simplified access to properties of modules configuration                                                     |
| \cs\Core                     | low level system configuration, provides encryption, sending API requests                                              |
| \cs\DB                       | Databases interface                                                                                                    |
| \cs\DB\Accessor              | abstract class, is used for simplifying work with db                                                                   |
| \cs\Encryption               | encryption functionality                                                                                               |
| \cs\Event                    | events subscribing and dispatching                                                                                     |
| \cs\Group                    | all work with groups                                                                                                   |
| h                            | interface for html generation (inherits everything from `h\Base` class)                                                |
| h\Base                       | inherits basic functionality from `nazarpc\BananaHTML` and customizes it for CleverStyle CMS                           |
| \cs\Index                    | modules execution, blocks generating                                                                                   |
| \cs\Key                      | generating/getting/setting/checking of keys, keys may be stored with some attached information                         |
| \cs\Language                 | multilingual user interface                                                                                            |
| \cs\Mail                     | mail sending functionality, inherits PHPMailer                                                                         |
| \cs\Menu                     | menu class is used in administration for generating second and third level of menu                                     |
| \cs\Page                     | resulting page generation                                                                                              |
| \cs\Permission               | all work with permissions                                                                                              |
| \cs\Route                    | route processing                                                                                                       |
| \cs\Session                  | responsible for current user session                                                                                   |
| \cs\Storage                  | files storing interface                                                                                                |
| \cs\Text                     | multilingual user content                                                                                              |
| \cs\User                     | all work with users                                                                                                    |
| \cs\User\Properties          | simplified access to user data                                                                                         |

### Supplementary classes:

| Class                        | Description                                                                                                            |
|------------------------------|------------------------------------------------------------------------------------------------------------------------|
| \cs\False_class              | is used in some classes for chaining calls                                                                             |
| PHPMailer                    | [PHPMailer](https://github.com/Synchro/PHPMailer) class used for mail sending                                          |
| smtp                         | additional class for PHPMailer for SMTP support                                                                        |
| nazarpc\BananaHTML           | [BananaHTML](https://github.com/nazar-pc/BananaHTML) class is inherited by `h\Base` class and used for HTML generation |

### Traits

| Trait                        | Description                                                                                                            |
|------------------------------|------------------------------------------------------------------------------------------------------------------------|
| \cs\Singleton                | is used by other classes in order to realize Singleton pattern                                                         |
| \cs\Permission\All           | trait has several protected methods and is used by `cs\Group` and `cs\User` classes.                                   |

**h** class is used as static, other basic classes are used as singletons

Classes in `cs` namespace can be redefined without change by placing class with the same interface into namespace `cs\custom`. This means, that custom class
can even inherit system one. Usually such classes are placed into separate files into `custom` directory, in order to be included before first usage.
