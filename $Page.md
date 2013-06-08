*$Page* - is global object, that provides functionality of page generation: content, meta-tags, errors pages, etc.

### [Methods](#methods) [Properties](#properties) [Triggers](#triggers)

<a id="methods" />
###[Up](#wrapper) Methods

*$Page* object has next public methods:
* content()
* title()
* notice()
* warning()
* error()
* canonical_url()
* json()
* css()
* js()
* css_includes_processing()
* link()
* atom()
* rss()
* og()
* init()
* set_theme()
* set_color_scheme()
* replace()
* __finish()

#### cs\Page content($add : string, $level = false : bool|int)
Is used to add content on page.

#### cs\Page title($add : text, $replace = false : bool)
Is used to add (or replace) page title.

#### cs\Page notice($notice_text : string)
Is used for warning of the top of page.

#### cs\Page warning($warning_text : string)
Is used for notification of the top of page.

#### error($custom_text = null : null|string, $json = false : bool)
Is used to display error page, and stop further execution, if constant *ERROR_CODE* is defined - value will be used as HTTP error code, otherwise *500* assumed.

#### cs\Page canonical_url($url : string)
Is used for manual specifying of canonical url of page.

#### cs\Page json($add : mixed)
Is used mainly in API, shows specified data (array/string/number) in json format.

#### cs\Page css($add : string|string[], $mode = 'file' : string)
Is used to add css to page, can add links to css files and add inline css styles:

	global $Page;
	$Page->css(
		'themes/CleverStyle/css/general.css'
	)->css(
		'body { background-color: #fff; }',
		'code'
	);

#### cs\Page css_includes_processing(&$data : string, $file : string)
Is used to process css files and embed css imports, images, fonts into one resulting css file. It is used to minimize number of requests to server, also, resulting file may be compressed with gzip.

#### cs\Page link($data : array)
Is used for adding `<link>` tags.

#### cs\Page atom($href : string, $title = 'Atom Feed' : string)
Is used for simple adding of atom feed (actually, wrapper for `$Page->link()` method)

#### cs\Page rss($href : string, $title = 'RSS Feed' : string)
Is used for simple adding of rss feed (actually, wrapper for `$Page->link()` method)

#### cs\Page og($property : string, $content : string|string[], $custom_prefix = 'og:' : string)
Is used to add Open Graph protocol information (some general information, like description, title, is substituted automatically from corresponding meta tags, but may be replaced)

#### cs\Page init($title : string, $keywords : string, $description : string, $theme : string, $color_scheme : string)
Method for initialization (reinitialization), is used by system.

#### cs\Page set_theme($theme : string)
Is used for theme changing (in most cases there is no need to use this method directly).

#### cs\Page set_color_scheme($color_scheme : string)
Is used for color scheme changing (in most cases there is no need to use this method directly).

#### cs\Page replace($search : string|string[], $replace = '' : string|string[])
Is used for replacing anything in source code of finally generated page. Supports regular expressions.

#### cs\Page __finish($search : string|string[], $replace = '' : string|string[])
Is called automatically before destruction, runs final page generation.

<a id="properties" />
###[Up](#wrapper) Properties

*$Page* object has next public properties:

* Content
* pre_Html
* Html
* Keywords
* Description
* Title
* $Head
* pre_Body
* Header
* mainmenu
* mainsubmenu
* menumore
* Left
* Top
* Right
* Bottom
* Footer
* post_Body
* level
* interface
* user_avatar_image
* header_info
* head_prefix
* no_head

#### Content
String with main page content, which may be added with `$Page->content()` method.


<a id="triggers" />
###[Up](#wrapper) Triggers

*$Page* object supports next triggers:
* System/Page/pre_display
* System/Page/get_header_info
* System/Page/rebuild_cache
* System/Page/external_login_list