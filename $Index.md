`$Index` - is system object, that provides functionality of rendering modules pages, plugins, blocks, admin/api pages, etc., and also allow to control this process, instance can be obtained in such way:
```php
<?php
$Index	= \cs\Index::instance();
```

### [Methods](#methods) [Properties](#properties) [Events](#events)

<a name="methods" />
###[Up](#) Methods

`$Index` object has next public methods:
* __finish()

#### __finish()
Is called automatically before destruction, runs execution of modules, plugins, blocks execution and others important actions.

<a name="properties" />
###[Up](#) Properties

`$Index` object has next public properties:

* controller_path

#### $controller_path : string[]
Path that will be used by controller to render page

<a name="events" />
###[Up](#) Events

`$Index` object supports next events:
* System/Index/block_render
* System/Index/construct
* System/Index/load/before
* System/Index/load/after

#### System/Index/block_render
This event is used for custom rendering (or even rendering skipping) for certain blocks. Array:

```
[
	'index'			=> $index,			//Block index
	'blocks_array'	=> &$blocks_array	//Reference to array in form ['top' => '', 'left' => '', 'right' => '', 'bottom' => '']
]
```
is set as parameter for event. *&$blocks_array* reference is used for storing of rendered blocks, so, rendered block should be as added to corresponding position element of this array (in html string form). Also after custom rendering closure for event should return boolean `false` to stop further block rendering.

#### System/Index/construct
This event is used mainly by modules, and executes in constructor right before plugins inclusion and running of *prepare.php* of current module.

#### System/Index/load/before
This event is used mainly by plugins, and executes before current module, blocks.

#### System/Index/load/after
This event is used mainly by plugins, and executes after current module, blocks.
