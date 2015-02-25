[CleverStyle CMS 1.54.0+build-880 Core](https://dl.dropbox.com/u/62195352/CleverStyle%20CMS/CleverStyle_CMS_1.54.0+build-880_Core.phar.php) - Core without built-in components

[CleverStyle CMS 1.54.0+build-880 Full](https://dl.dropbox.com/u/62195352/CleverStyle%20CMS/CleverStyle_CMS_1.54.0+build-880_Full.phar.php) - Core with all components mentioned below

Modules:
* [Blogs 0.111.0+build-129](https://dl.dropbox.com/u/62195352/CleverStyle%20CMS/module_Blogs_0.111.0+build-129.phar.php) - simple blogging functionality
* [Comments 0.031.1+build-36](https://dl.dropbox.com/u/62195352/CleverStyle%20CMS/module_Comments_0.031.1+build-36.phar.php) - adds comments functionality to other modules
* [Content 0.14.0+build-18](https://dl.dropbox.com/u/62195352/CleverStyle%20CMS/module_Content_0.14.0+build-18.phar.php) - simple content functionality. May be used by other components or stand-alone
* [Cron 0.010.0+build-10](https://dl.dropbox.com/u/62195352/CleverStyle%20CMS/module_Cron_0.010.0+build-10.phar.php) - provides GUI for crontab, scheduled tasks
* [Deferred tasks 0.5.1+build-12](https://dl.dropbox.com/u/62195352/CleverStyle%20CMS/module_Deferred_tasks_0.5.1+build-12.phar.php) - deferred tasks allows other components to create tasks, that can be executed not immediately, but little bit later
* [Disqus 1.3.0+build-7](https://dl.dropbox.com/u/62195352/CleverStyle%20CMS/module_Disqus_1.3.0+build-7.phar.php) - integration of Disqus commenting service, adds comments functionality to other modules
* [Feedback 0.010+build-10](https://dl.dropbox.com/u/62195352/CleverStyle%20CMS/module_Feedback_0.010+build-10.phar.php) - simple feedback module, sends message to admin's email
* [HttpServer 0.7.1+build-10](https://dl.dropbox.com/u/62195352/CleverStyle%20CMS/module_Http_server_0.7.1+build-10.phar.php) - Http server based on [React](https://github.com/reactphp/react), potentially consumes less memory and works much faster that mod-php5 and php-fpm (and even pure HHVM too)
* [HybridAuth 2.2.2+git-cs17](https://dl.dropbox.com/u/62195352/CleverStyle%20CMS/module_HybridAuth_2.2.2+git-cs17.phar.php) - module wrapper for [HybridAuth](https://github.com/hybridauth/hybridauth) library for integration with social networks and other services - authentication and contacts detection
* [OAuth2 1.6.0+build-58](https://dl.dropbox.com/u/62195352/CleverStyle%20CMS/module_OAuth2_1.6.0+build-58.phar.php) - provides realization of OAuth 2 authorization protocol (server side)
* [Photo gallery 0.040.0+build-54](https://dl.dropboxusercontent.com/u/62195352/CleverStyle%20CMS/module_Photo_gallery_0.040.0+build-54.phar.php) - simple photo gallery module, powered by Fotorama, Plupload and SimpleImage components
* [Plupload 2.1.2-cs14](https://dl.dropbox.com/u/62195352/CleverStyle%20CMS/module_Plupload_2.1.2-cs14.phar.php) - integration of [Plupload](https://github.com/moxiecode/plupload) for files uploading, adds files uploading functionality to other modules
* [Polls 1.8.0+build-10](https://dl.dropbox.com/u/62195352/CleverStyle%20CMS/module_Polls_1.8.0+build-10.phar.php) - provides polls functionality to other modules
* [Shop 0.100.1+build-140](https://dl.dropbox.com/u/62195352/CleverStyle%20CMS/module_Shop_0.100.1+build-140.phar.php) - provides simple, but highly extensible and customizable shopping functionality
* [Static pages 0.053.1+build-57](https://dl.dropbox.com/u/62195352/CleverStyle%20CMS/module_Static_pages_0.053.1+build-57.phar.php) - allows to create static pages like About page or pages without interface, for example for site owner verification
* [WebSockets 0.24.0+build-38](https://dl.dropbox.com/u/62195352/CleverStyle%20CMS/module_WebSockets_0.24.0+build-38.phar.php) - allows to create static pages like About page or pages without interface, for example for site owner verification

Plugins:
* [Fotorama 4.6.2-cs4](https://dl.dropboxusercontent.com/u/62195352/CleverStyle%20CMS/plugin_Fotorama_4.6.2-cs4.phar.php) - integration of [Fotorama](https://github.com/artpolikarpov/fotorama) jQuery gallery into CleverStyle CMS
* [SimpleImage 2.5.3-cs2](https://dl.dropboxusercontent.com/u/62195352/CleverStyle%20CMS/plugin_SimpleImage_2.5.3-cs2.phar.php) - integration of [SimpleImage](https://github.com/claviska/SimpleImage) class into CleverStyle CMS
* [Prism 0.0.1-cs3](https://dl.dropboxusercontent.com/u/62195352/CleverStyle%20CMS/plugin_Prism_0.0.1-cs3.phar.php) - integration of [Prism](http://prismjs.com/index.html) syntax highlighter into CleverStyle CMS
* [TinyMCE 4.1.6-cs3](https://dl.dropbox.com/u/62195352/CleverStyle%20CMS/plugin_TinyMCE_4.1.6-cs3.phar.php) - integration of [TinyMCE](https://github.com/tinymce/tinymce) WYSIWYG Editor for providing simpler content editing

Themes:
* [DarkEnergy 1.6.0+build-19](https://dl.dropbox.com/u/62195352/CleverStyle%20CMS/theme_DarkEnergy_1.6.0+build-19.phar.php) - Dark theme used on CleverStyle.org
* [Tenebris 1.11.0+build-23](https://dl.dropbox.com/u/62195352/CleverStyle%20CMS/theme_Tenebris_1.11.0+build-23.phar.php) - Another dark theme designed by Dmitry Kirsanov

### TROUBLESHOOTING:

If instead of file downloading you see some weird symbols - make right mouse click on link and choose something like "Download as...".

If you get error like

	Parse error: syntax error, unexpected '~' in ../../CleverStyle_CMS.phar.php on line 123

This means you have old version of PHP, please upgrade at least to 5.4 or better to 5.6.
