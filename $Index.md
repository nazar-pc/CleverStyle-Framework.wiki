<a id="up" />
*$Index* - is global object, that provides functionality of modules running, plugins, blocks, admin/api pages, menus generation, etc., and also allow to control this process.

### [Methods](#methods) [Properties](#properties) [Constants](#constants)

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

*$Index* object has next public properties:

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

#### savefile
String name of save file for admin pages. Default value is *save*

#### form
Whether or not wrap content in form tag. By default *false* for all pages excluding admin.

#### file_upload
Boolean, allows add attributes for form tag to allow files uploading, *false* by default.

#### form_attributes
Array, allows to add custom attributes to form tag in form *['attr' => 'value']*.

#### action
Value of action attribute for form tag, by default is equal to *[admin/]MODULE/part/subpart*, may be changed if this is needed.

#### buttons
Boolean, shows buttons under the form, *true* by default.

#### save_button
Boolean, shows save button under the form, *true* by default.

#### apply_button
Boolean, shows apply and cancel buttons button under the form, *true* by default.

#### cancel_button
String, *' disabled'* by default, that means this button will be visible but disabled, need to be set to *true* to enable button.

#### cancel_button_back
Boolean, changes behavior of cancel button to work as "back" button, *false* by default. Ignores properties:
* buttons
* cancel_button

#### reset_button
Boolean, shows reset button under the form, *true* by default.

#### post_buttons
String, allows to add custom buttons after save/apply/cancel/reset button.

#### init_auto
Boolean, allows to control initialization (loading of module structure, including of necessary module files, inclusion of save file), *true* by default, and in most cases there is no need to disable this.

#### generate_auto
Boolean, allows to control generation (module page generation, menus rendering, blocks processing, adding of form with save/apply/cancel/reset and/or custom users buttons), *true* by default, and in most cases there is no need to disable this.

#### title_auto
Boolean, allows to control automatic title generation, *true* by default.

#### stop
Boolean, gives the ability to stop further processing, *false* by default.

<a id="constants" />
###[Up](#up) Constants

*$Index* object doesn't defines global constants by itself, but uses some optional constants that impacts on its behavior. As for now there is only one constant, that is used there:
* ERROR_CODE

#### ERROR_CODE
If defined - further processing is stopped, and specified error code will be used for error displaying to the user (for example, you can define it with 403 code if access is denied, and this is all you need).