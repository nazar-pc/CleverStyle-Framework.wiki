`$Index` - is system object, that provides functionality of modules running, plugins, blocks, admin/api pages, etc., and also allow to control this process, instance can be obtained in such way:
```php
<?php
$Index	= \cs\Index::instance();
```

### [Methods](#methods) [Properties](#properties) [Triggers](#triggers)

<a name="methods" />
###[Up](#) Methods

`$Index` object has next public methods:
* save()
* apply()
* cancel()
* content()
* in_admin()
* __finish()

#### bool save($result = null : bool|null)
Is used to display save message (result is given as boolean) both in case of success and failure.
If no value given - works like `$Config->save()` with message.

#### bool apply($result = null : bool|null)
Is used to display apply message (result is given as boolean) both in case of success and failure.
If no value given - works like `$Config->save()` with message.

#### cancel($system = true : bool)
Is used to display cancel message, if `$system = true`, will also run `$Config->cancel()`.

#### cs\Index content($add : string, $level = false : bool|int)
Is used to add content on page, uses another level of abstraction, than `$Page->comment()` (for instance, automatically adds form if configured).
Step-wise code indentation levels may be added with the help of `$level` parameter by specifying of integer number with indentation level.

#### bool in_admin()
Whether current page is administration and user is admin

#### __finish()
Is called automatically before destruction, runs execution of modules, plugins, blocks execution and others important actions.

<a name="properties" />
###[Up](#) Properties

`$Index` object has next public properties:

* Content
* form
* file_upload
* form_attributes
* action
* buttons
* save_button
* apply_button
* cancel_button
* cancel_button_back
* reset_button
* post_buttons
* init_auto
* generate_auto
* title_auto
* route_path
* route_ids

#### Content
String with main page content, which may be added with `$Index->content()` method.

#### form
Whether or not wrap content in form tag. By default `false` for all pages excluding admin.

#### file_upload
Boolean, allows add attributes for form tag to allow files uploading, `false` by default.

#### form_attributes
Array, allows to add custom attributes to form tag in form `['attr' => 'value']`.

#### action
Value of action attribute for form tag, by default is equal to *[admin/]MODULE/part/subpart*, may be changed if this is needed.

#### buttons
Boolean, shows buttons under the form, `true` by default.

#### save_button
Boolean, shows save button under the form, `true` by default.

#### apply_button
Boolean, shows apply and cancel buttons button under the form, `true` by default.

#### cancel_button
String, *' disabled'* by default, that means this button will be visible but disabled, need to be set to `true` to enable button.

#### cancel_button_back
Boolean, changes behavior of cancel button to work as "back" button, `false` by default. Ignores properties:
* buttons
* cancel_button

#### reset_button
Boolean, shows reset button under the form, `true` by default.

#### post_buttons
String, allows to add custom buttons after save/apply/cancel/reset button.

#### init_auto
Boolean, allows to control initialization (loading of module structure, including of necessary module files, inclusion of save file), `true` by default, and in most cases there is no need to disable this.

#### generate_auto
Boolean, allows to control generation (module page generation, blocks processing, adding of form with save/apply/cancel/reset and/or custom users buttons), `true` by default, and in most cases there is no need to disable this.

#### title_auto
Boolean, allows to control automatic title generation, `true` by default.

#### route_path
Like Config::$route property, but excludes numerical items

#### route_ids
Like Config::$route property, but only includes numerical items (opposite to route_path property)

<a name="triggers" />
###[Up](#) Triggers

`$Index` object supports next triggers:
* System/Index/block_render
* System/Index/construct
* System/Index/preload
* System/Index/postload

#### System/Index/block_render
This trigger is used for custom rendering (or even rendering skipping) for certain blocks. Array:

	[
		'index'			=> $index,			//Block index
		'blocks_array'	=> &$blocks_array	//Reference to array in form ['top' => '', 'left' => '', 'right' => '', 'bottom' => '']
	]
is set as parameter for trigger. *&$blocks_array* reference is used for storing of rendered blocks, so, rendered block should be as added to corresponding position element of this array (in html string form). Also after custom rendering closure for trigger should return boolean `false` to stop further block rendering.

#### System/Index/construct
This trigger is used mainly by modules, and executes in constructor right before plugins inclusion and running of *prepare.php* of current module.

#### System/Index/preload
This trigger is used mainly by plugins, and executes before current module, blocks.

#### System/Index/postload
This trigger is used mainly by plugins, and executes after current module, blocks.
