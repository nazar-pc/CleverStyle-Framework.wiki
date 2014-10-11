`$Page` - is system object, that provides functionality of page generation: content, meta-tags, errors pages, etc. Instance can be obtained in such way:
```php
<?php
$Page	= \cs\Page::instance();
```

### [Methods](#methods) [Properties](#properties) [Triggers](#triggers) [\cs\Page\Includes_processing class](#includes-processing-class) [\cs\Page\Meta class](#meta-class)

<a name="methods" />
###[Up](#) Methods

`$Page` object has next public methods:
* content()
* title()
* success()
* notice()
* warning()
* error()
* canonical_url()
* json()
* css()
* html()
* js()
* config()
* link()
* atom()
* rss()
* init()
* set_theme()
* set_color_scheme()
* replace()
* __finish()

#### cs\Page content($add : string, $level = false : bool|int)
Is used to add content on page.

#### cs\Page title($add : text, $replace = false : bool)
Is used to add (or replace) page title.

#### cs\Page success($success_text : string)
Display success message on the top of page.

#### cs\Page notice($notice_text : string)
Display notice message on the top of page.

#### cs\Page warning($warning_text : string)
Display warning message on the top of page.

#### error($custom_text = null : null|string, $json = false : bool)
Is used to display error page, and stop further execution, if error code was given with `error_code()` function - that value will be used as HTTP error code, otherwise *500* assumed.

#### cs\Page canonical_url($url : string)
Is used for manual specifying of canonical url of page.

#### cs\Page json($add : mixed)
Is used mainly in API, shows specified data (array/string/number) in json format.

#### cs\Page css($add : string|string[], $mode = 'file' : string)
Is used to add css to page, can add links to css files and add inline css styles:
```php
<?php
$Page	= \cs\Page::instance();
$Page->css(
	'themes/CleverStyle/css/general.css'
)->css(
	'body { background-color: #fff; }',
	'code'
);
```

#### cs\Page html($add : string|string[], $mode = 'file' : string)
Is used to add Web Component (Polymer elements) to page, can add links to html files and add inline html code:
```php
<?php
$Page	= \cs\Page::instance();
$Page->html(
	'themes/CleverStyle/html/general.html'
);
```

#### cs\Page js($add : string|string[], $mode = 'file' : string)
Is used to add js to page, can add links to js files and add inline js code:
```php
<?php
$Page	= \cs\Page::instance();
$Page->js(
	'themes/CleverStyle/js/general.js'
)->js(
	'var test_var = "value";',
	'code'
);
```

#### cs\Page config($config_structure : mixed, $target : string)
Add config on page to make it available on frontend:
```php
<?php
<?php
$Page	= \cs\Page::instance();
$Page->config([
	'max_file_size'	=> $Config->module('Plupload')->max_file_size
], 'cs.plupload');
```

#### cs\Page link($data : array)
Is used for adding `<link>` tags.

#### cs\Page atom($href : string, $title = 'Atom Feed' : string)
Is used for simple adding of atom feed (actually, wrapper for `$Page->link()` method)

#### cs\Page rss($href : string, $title = 'RSS Feed' : string)
Is used for simple adding of rss feed (actually, wrapper for `$Page->link()` method)

#### cs\Page init($title : string, $keywords : string, $description : string, $theme : string, $color_scheme : string)
Method for initialization (reinitialization), is used by system.

#### cs\Page set_theme($theme : string)
Is used for theme changing (in most cases there is no need to use this method directly).

#### cs\Page set_color_scheme($color_scheme : string)
Is used for color scheme changing (in most cases there is no need to use this method directly).

#### cs\Page replace($search : string|string[], $replace = '' : string|string[])
Is used for replacing anything in source code of finally generated page. Supports regular expressions.

#### __finish($search : string|string[], $replace = '' : string|string[])
Is called automatically before destruction, runs final page generation.

<a name="properties" />
###[Up](#) Properties

`$Page` object has next public properties:

* Content
* pre_Html
* Html
* Description
* Title
* Head
* pre_Body
* Left
* Top
* Right
* Bottom
* post_Body
* level
* interface

#### Content, pre_Html, Html, Description, Title, Head, pre_Body, Left, Top, Right, Bottom, post_Body
All this properties are used to store generated data, and substituting into template. If there is need to add some not foreseen tags or modify - these properties may be used.

#### level
This is array with code intending values for each elements, that will be substituted into template:

	$level = [
		'Head'		=> 0,
		'pre_Body'	=> 0,
		'Left'		=> 2,
		'Top'		=> 2,
		'Content'	=> 3,
		'Bottom'	=> 2,
		'Right'		=> 2,
		'post_Body'	=> 0
	]

Values may be redefined if it is needed.

#### interface
If *false* - page interface will not be displayed, just content (typical example - API responses).

<a name="triggers" />
###[Up](#) Triggers

`$Page` object supports next triggers:
* System/Page/pre_display
* System/Page/display
* System/Page/rebuild_cache
* System/Page/external_sign_in_list

#### System/Page/pre_display
This trigger is used for adding scripts, styles and some modifications with content and executed before page generation. Usually is used by modules and plugins in order to add their styles and scripts.

#### System/Page/display
This trigger is used for modifying final page right before output.

#### System/Page/rebuild_cache
Is used for rebuilding of JavaScript/CSS cache, executed after system cache generation.

#### System/Page/external_sign_in_list
Is used for integration of external login ways (for example, through social networks) into system login form, actually handled by theme itself. Parameters array:

	[
		'list'	=> &$list	//Reference to the list of external login systems
	]

`&$list` parameter contains html code, that will be added to the end of login form. Example from HybridAuth module:
```php
\cs\Trigger::instance()->register(
	'System/Page/external_sign_in_list',
	function ($data) {
		$Config			= Config::instance();
		$Page			= Page::instance();
		$User			= User::instance();
		if (!(
			$Config->core['allow_user_registration'] &&
			$Page->interface &&
			$User->guest() &&
			!$User->bot()
		)) {
			return;
		}
		$providers		= $Config->module('HybridAuth')->providers;
		foreach ($providers as $provider => $pdata) {
			if (!$pdata['enabled']) {
				unset($providers[$provider]);
			}
		}
		unset($provider, $pdata);
		if (!count($providers)) {
			return;
		}
		$L				= Language::instance();
		$icon_mapper	= function ($provider) {
			switch ($provider) {
				case 'Facebook':
					return 'facebook';
				case 'Foursquare':
					return 'foursquare';
				case 'GitHub':
					return 'github';
				case 'Google':
					return 'google-plus';
				case 'Instagram':
					return 'instagram';
				case 'LinkedIn':
					return 'linkedin';
				case 'Tumblr':
					return 'tumbrl';
				case 'Twitter':
					return 'twitter';
				case 'Vkontakte':
					return 'vk';
				default:
					return false;
			}
		};
		$data['list']	= h::{'ul.cs-hybrid-auth-providers-list li'}(
			[
				$L->or_sign_in_with,
				[
					'class'	=> 'uk-nav-header'
				]
			],
			array_map(
				function ($provider) use ($L, $icon_mapper) {
					return [
						h::a(h::icon($icon_mapper($provider)).$L->$provider),
						[
							'data-provider'	=> $provider,
							'class'			=> "cs-hybrid-auth-$provider"
						]
					];
				},
				array_keys($providers)
			)
		);
	}
);
```

<a name="includes-processing-class" />
###[Up](#) \cs\Page\Includes_processing class
Class includes few methods used for processing CSS and HTML files before putting into cache. Is used by `cs\Page` and most of times there is no need to use it manually.

This class has next public static methods:
* css()
* html()

#### string css($data : string, $file : string)
Is used to process css files and embed css imports, images, fonts into one resulting css file. It is used to minimize number of requests to server, also, resulting file may be compressed with gzip.

#### string html($data : string, $file : string, $base_filename : string, $destination : bool|string)
Is used to process html files with Web Components and analyses file for scripts and styles, combines them into resulting files in order to optimize loading process.
Optionally vulcanization can be used.

<a name="meta-class" />
###[Up](#) \cs\Page\Meta class
Class is Singleton and includes few methods used for generating necessary meta tags (especially Open Graph protocol tags).

This class has next public methods:
* image()
* __call()
* render()

#### cs\Page\Meta image($images : string|string[])
Common wrapper to add all necessary meta tags with images

#### cs\Page\Meta __call($type : string, $params : mixed[])
Common wrapper for generation of various Open Graph protocol meta tags. Meta tags intended to be generated using magic methods:
```php
<?php
$Meta = \cs\Page\Meta::instance();
$Meta->blog();
```
results
```html
<meta content="blog" property="og:type">
```
```php
<?php
$Meta = \cs\Page\Meta::instance();
$Meta
	->article()
	->article('published_time', date('Y-m-d', $post['date'] ?: TIME))
	->article('tag', ['magic'. 'awesome']);
```
results
```html
<meta content="article" property="og:type">
<meta content="2014-10-02" property="article:published_time">
<meta content="magic" property="article:tag">
<meta content="awesome" property="article:tag">
```

#### render()
Generates Open Graph protocol information, and puts it into HTML.
Usually called by system itself, there is no need to call it manually.

Also class has next public properties:
* head_prefix
* no_head

#### head_prefix
Is used for specifying of *prefix* attribute of `<head>`, that may be needed sometimes, this help avoid conflicts, when prefix is set by system too (for example for Open Graph protocol).

#### no_head
If set to *true* - `<head>` tag will not be generated by system (for example, when there is such tag in template).

