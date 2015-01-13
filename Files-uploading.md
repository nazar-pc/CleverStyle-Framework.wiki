First of all, files uploading is implemented not by system core, but by modules (for instance, Plupload) with `file_upload` functionality.

However, since files uploading is crucial feature for many applications, how files uploading should work is specified here in order to maintain cross-compatible modules.

<a name="frontend" />
### Frontend
On frontend side there is one simple method `cs.file_upload(button, success, error, progress, multi, drop_element)`.

All arguments are optional!

* `button` - DOM element or jQuery object, clicking on which files selection dialog will appear
* `success` - callback that will be called after successful uploading of all files, accepts one argument `files` with array of absolute urls of all uploaded files
* `error` - callback that will be called if error occurred in Plupload, accepts one argument `error` with object `{code: numeric error code, message: string error message}`
* `progress` - callback that will be called when file uploading progress changes, accepts 4 arguments `percent`, `size`, `uploaded_size`, `name` current progress in percents, total file size in bytes, size of uploaded part in bytes and file name
* `multi` - allows to enable multiple files selection (defaults to `false`)
* `drop_element` - if specified - it will be possible to drop files on that element for uploading (defaults to `button`, first argument)

Method returns object, which can be used for some necessary actions:
* `stop` - call it if you want to stop upload process at any time
* `destroy` - call it if you want to destroy uploader instance
* `browse` - call it if you want to manually trigger files selection dialog

This is basically all on frontend, you just specify where to click or where to drop file and get array of URLs to uploaded files in callback, however, that files will be removed soon if you do not finish uploading process on backend.

<a name="backend" />
### Backend
On backend side there are 2 triggers that are used to associate uploaded file with some tag.

The idea here is to keep tracking on all files, that is why if file is kept if only associated with at least one tag.

First trigger is `System/upload_files/add_tag`, usage:
```php
<?php
\cs\Trigger::instance()->run(
	'System/upload_files/add_tag',
	[
		'tag'	=> "Items/10",
		'url'	=> $uploaded_file_url
	]
);
```

Where usually `tag` starts with module name which uploaded file and some identifier that uniquely connects with some item in module.

Both `tag` and `url` are required.

Second trigger is `System/upload_files/del_tag`, usage:
```php
<?php
\cs\Trigger::instance()->run(
	'System/upload_files/del_tag',
	[
		'tag'	=> "Items/10",
		'url'	=> $uploaded_file_url
	]
);
```

Where arguments are the same, but both `tag` and `url` are optional, so you can:
* remove all files for specified tag (for instance, all images of some article)
* remove file regardless of tag where it is used (rarely used)
* remove tag for specific file (for example, if some article was edited and image is not used there anymore) 

For searching files in any HTML code next RegExp usually is used:
```php
<?php
preg_match_all('/"(http[s]?:\/\/.*)"/Uims', $some_text, $found_files);
```

It will work fine, because mentioned triggers will ignore all URLs which are not actually uploaded files registered in system.
