*$Core* - is global object, that responses for some core functionality. This is first global object, which is created.

Object provides loading of base system configuration, creating of global objects, encryption, API requests sending, and triggers processing.

### [Methods](#methods) [Properties](#properties) [Constants](#constants)

<a id="methods" />
###[Up](#wrapper) Methods

*$Config* object has next public methods:
* get()
* set()
* create()
* destroy()
* encrypt()
* decrypt()
* api_request()
* reguster_trigger()
* run_trigger()

#### bool|string get($item : string)
Getting of base configuration parameter (which are defined in configuration file).

Also there is simplified way to get item - to get it as property of object:

	global $Core;
	$Core->get('timezone');
	$Core->timezone;

#### set($item : string, $value : string)
Setting of base configuration parameter (available only at object construction, i.e. from file *config/main.php*). Also works with items as properties:

	global $Core;
	$Core->set('parameter', 'value');
	$Core->parameter = 'value';

#### bool|object create($class : array|string|string[], $object_name = null : bool|null)
Is used for creation of global objects. There are several ways to create global object:

	global $Core;
	$Core->create('cs\\Config');		//Object will be stored in global variable $Config
	$Core->create('_cs\\Mail');			//Object will be stored in global variable $Mail, but it will be instance of class Loader,
										//actual object will be created at any access to object
										//(for example, mail sending is not required on every page)
	$Core->create('cs\\Language', 'L');	//Object will be stored in global variable $L
	$Core->create([						//Creation of several objects with array (real example)
		'cs\\Error',
		'cs\\Cache',
		'cs\\Text',
		['cs\\Language',	'L'],
		'cs\\Page',
		['cs\\DB',			'db'],
		'_cs\\Storage',
		'cs\\Config',
		'_cs\\Mail',
		'_cs\\Key',
		'cs\\User',
		'cs\\Index'
	]);

The reason of this method creation and using such way is flexibility.

Classes supposed to be somewhere inside *cs* namespace. And when we call to create object, desired class firstly is searching in *cs/custom* namespace. This means, that you can declare, for example, *cs/custom/Cache* class, and it will be used instead of *cs/Cache*. Moreover, *cs/custom/Cache* class can be inherited from *cs/Cache*, and for instance only add some methods or slightly change they behavior (or even fix some bug), saving compatibility with original one, and with high probability everything will continue to work after system update.

#### destroy($object : string|string[])
Is used to destroy of object, created with *create()* method. Anyway, non-destroyed objects will be destroyed automatically.

#### bool|string encrypt($data : string, $key : bool|string)
Is used for encryption of data.

#### bool|string decrypt($data : string, $key : bool|string)
Is used for decryption of data.

#### array api_request($path : string, $data : mixed)
Is used for api requests. Such requests will be called for every physical mirror (excluding current). Actually this is wrapper of *send()* method.

	global $Core;
	$Core->api_request('System/admin/cache/clean_cache/api');

#### bool|string send($url : string, $data : mixed)
Sends api request to specified host. Like api_request, but for single host.

#### bool register_trigger($trigger : string, $closure : Closure)
Registration of trigger. [More details, and example of use](https://github.com/nazar-pc/CleverStyle-CMS/wiki/Triggers#wiki-registration)

#### bool run_trigger($trigger : string, $data = null : mixed)
Running of trigger. [More details, and example of use](https://github.com/nazar-pc/CleverStyle-CMS/wiki/Triggers#wiki-running)

<a id="properties" />
###[Up](#wrapper) Properties

*$Core* object has next public properties:

* Loaded
* destroy_priority

#### Loaded
Array with list of loaded objects, and information about amount of used memory and creation time

	{
	  "Error": [
		1363539968.48,
		457224
	  ],
	  "Cache": [
		1363539968.4802,
		473096
	  ],
	  "Text": [
		1363539968.4803,
		477656
	  ],
	  "L": [
		1363539968.4823,
		666488
	  ],
	  "Page": [
		1363539968.4824,
		698472
	  ],
	  "db": [
		1363539968.4825,
		704728
	  ],
	  "Config": [
		1363539968.4909,
		886656
	  ],
	  "User": [
		1363539968.4961,
		998624
	  ],
	  "Static_pages": [
		1363539968.4968,
		1124496
	  ],
	  "Index": [
		1363539968.4972,
		1124512
	  ]
	}

#### destroy_priority
Destroying priority of global objects, because objects may depend on each other.

	[
		'Page',
		'User',
		'Config',
		'Key',
		'db',
		'L',
		'Text',
		'Cache',
		'Storage',
		'Error'
	]

<a id="constants" />
###[Up](#wrapper) Constants

At creation *$Core* object defines several global constants:
* DOMAIN

#### DOMAIN
Domain of main mirror