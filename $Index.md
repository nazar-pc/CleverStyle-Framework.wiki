`$Index` - is system object, that provides functionality of modules running, plugins, blocks, admin/api pages, menus generation, etc., and also allow to control this process, instance can be obtained in such way:
```php
<?php
$Index	= \cs\Index::instance();
```

### [Methods](#methods) [Properties](#properties) [Constants](#constants) [Triggers](#triggers)

<a id="methods" />
###[Up](#wrapper) Methods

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
Is called automatically before destruction, runs execution of modules, plugins, blocks execution, menus generation and others important actions.

<a id="properties" />
###[Up](#wrapper) Properties

`$Index` object has next public properties:

* Content
* main_menu_auto
* main_sub_menu_auto
* main_menu_more_auto
* main_menu
* main_sub_menu
* main_menu_more
* savefile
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
* stop
* route_path
* route_ids

#### Content
String with main page content, which may be added with `$Index->content()` method.

#### main_menu_auto
Boolean value, if set to `true` (default) - menu will be generated automatically.

#### main_sub_menu_auto
Boolean value, if set to `true` (default is `false`) - sub menu (under main menu, second level) will be generated automatically.

#### main_menu_more_auto
Boolean value, if set to `true` (default is `false`) - more menu (under sub menu, third level) will be generated automatically.

#### main_menu
May contain array (generated automatically or customized by components) of data for main menu generation in the form:
```json
[
  [
    "A",
    {
      "href": "admin",
      "data-title": "Administration"
    }
  ],
  [
    "Home",
    {
      "href": "\/",
      "title": "Home"
    }
  ],
  [
    "Blogs",
    {
      "href": "Blogs",
      "title": "Blogs"
    }
  ],
  [
    "Feedback",
    {
      "href": "Feedback",
      "title": "Feedback"
    }
  ],
  [
    "Photo gallery",
    {
      "href": "Photo gallery",
      "title": "Photo gallery"
    }
  ],
  [
    "Test",
    {
      "href": "Test",
      "title": "Test"
    }
  ]
]
```

#### main_sub_menu
May contain array (generated automatically or customized by components) of data for main sub menu generation in the form:
```json
[
  [
    "General",
    {
      "href": "admin\/System\/general",
      "class": "uk-active"
    }
  ],
  [
    "Components",
    {
      "href": "admin\/System\/components",
      "class": ""
    }
  ],
  [
    "Users",
    {
      "href": "admin\/System\/users",
      "class": ""
    }
  ]
]
```

#### main_menu_more
May contain array (generated automatically or customized by components) of data for main menu more generation in the form:
```json
[
  [
    "Site info",
    {
      "href": "admin\/System\/general\/site_info",
      "class": "uk-active"
    }
  ],
  [
    "System",
    {
      "href": "admin\/System\/general\/system",
      "class": ""
    }
  ],
  [
    "Optimization",
    {
      "href": "admin\/System\/general\/optimization",
      "class": ""
    }
  ],
  [
    "Appearance",
    {
      "href": "admin\/System\/general\/appearance",
      "class": ""
    }
  ],
  [
    "Languages",
    {
      "href": "admin\/System\/general\/languages",
      "class": ""
    }
  ],
  [
    "About server",
    {
      "href": "admin\/System\/general\/about_server",
      "class": ""
    }
  ]
]
```

#### savefile
String name of save file for admin pages. Default value is *save*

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
Boolean, allows to control generation (module page generation, menus rendering, blocks processing, adding of form with save/apply/cancel/reset and/or custom users buttons), `true` by default, and in most cases there is no need to disable this.

#### title_auto
Boolean, allows to control automatic title generation, `true` by default.

#### stop
Boolean, gives the ability to stop further processing, `false` by default.

#### route_path
Like Config::$route property, but excludes numerical items

#### route_ids
Like Config::$route property, but only includes numerical items (opposite to route_path property)

<a id="constants" />
###[Up](#wrapper) Constants

`$Index` object doesn't defines global constants by itself, but uses some optional constants that impacts on its behavior. As for now there is only one constant, that is used there:
* ERROR_CODE
* IN_ADMIN

#### ERROR_CODE
If defined - further processing is stopped, and specified error code will be used for error displaying to the user (for example, you can define it with 403 code if access is denied, and this is all you need).

#### IN_ADMIN
`true` if current page is administration and user is admin.

<a id="triggers" />
###[Up](#wrapper) Triggers

`$Index` object supports next triggers:
* System/Index/block_render
* System/Index/mainmenu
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

#### System/Index/mainmenu
This trigger is used for preprocessing of modules items, displayed in main menu.  Array:

	[
		'path'	=> &$path,
		'title'	=> &$title,
		'hide'	=> &$hide
	]
is set as parameter for trigger. `&$path` is path to module index page, usually is set to localized module name processed by `path()` function, but can be changed, displayed module name can be changed by changing `&$title`, and finally, if module should not be displayed in menu –  set`&$hide` to false.

#### System/Index/construct
This trigger is used mainly by modules, and executes in constructor right before plugins inclusion and running of *prepare.php* of current module.

#### System/Index/preload
This trigger is used mainly by plugins, and executes before current module, blocks, menus processing.

#### System/Index/postload
This trigger is used mainly by plugins, and executes after current module, blocks, menus processing.
