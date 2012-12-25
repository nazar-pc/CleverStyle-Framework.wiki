Steps to create the simplest module:

1. Create module subdirectory in **components/modules**
2. Create index.html or index.php inside created directory with any content
3. Go to administration panel of web-site >> Components >> Modules
4. Click "Update modules list", created module will appear in modules list
5. Install module
6. Enable module
7. Click on module name, appeared in main menu
8. That's it! You have created module for CleverStyle CMS

Note: if you want to create module with php file, output should be done in next way:

	global $Page;
	$Page->content('Some content here');

Any other output will be ignored.

[Short video tutorial](https://www.youtube.com/watch?v=Ik2domjS2JU)