<a id="up" />
*$Index* - is global object, that provides functionality of modules running, plugins, blocks, admin/api pages, menus generation, etc., and also allow to control this process.

### [Methods](#methods) [Properties](#properties)

<a id="methods" />
###[Up](#up) Methods

*$Index* object has next public methods:
* save()
* apply()
* cancel()
* content()
* __finish()

#### bool save($result = null : bool|null)
Is used to display save message (result is given as boolean) both in case of success and failure.
If no value given - works like *$Config->save()* with message.

#### bool apply($result = null : bool|null)
Is used to display apply message (result is given as boolean) both in case of success and failure.
If no value given - works like *$Config->save()* with message.

#### cancel($system = true : bool)
Is used to display cancel message, if *$system = true*, will also run *$Config->cancel()*.

#### cs\Index content($add : string, $level = false : bool|int)
Is used to add content on page, uses another level of abstraction, than *$Page->comment()* (for instance, automatically adds form if configured).
Step-wise code indentation levels may be added with the help of *$level* parameter by specifying of integer number with indentation level.

#### __finish()
Is called automatically before destruction, runs execution of modules, plugins, blocks execution, menus generation and others important actions.

<a id="properties" />
###[Up](#up) Properties

*$Index* has next public properties:

* Content
* menu_auto
* submenu_auto
* menumore_auto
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

#### Content
String with main page content, which may be added with *$Index->content()* method.

#### menu_auto
Boolean value, if set to *true* (default) - menu will be generated automatically.

#### submenu_auto
Boolean value, if set to *true* (default is *false*) - sub menu (under main menu, second level) will be generated automatically.

#### menumore_auto
Boolean value, if set to *true* (default is *false*) - more menu (under sub menu, third level) will be generated automatically.