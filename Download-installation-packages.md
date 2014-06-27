[CleverStyle CMS 0.525.0+build-573 Core](https://dl.dropbox.com/u/62195352/CleverStyle%20CMS/CleverStyle_CMS_0.525.0+build-573_Core.phar.php) - Core without built-in components

[CleverStyle CMS 0.525.0+build-573 Full](https://dl.dropbox.com/u/62195352/CleverStyle%20CMS/CleverStyle_CMS_0.525.0+build-573_Full.phar.php) - Core with all components mentioned below

Modules:
* [Blogs 0.094.1+build-100](https://dl.dropbox.com/u/62195352/CleverStyle%20CMS/module_Blogs_0.094.1+build-100.phar.php) - simple blogging functionality
* [Comments 0.026.1+build-27](https://dl.dropbox.com/u/62195352/CleverStyle%20CMS/module_Comments_0.026.1+build-27.phar.php) - adds comments functionality to other modules
* [Content 0.8.1+build-10](https://dl.dropbox.com/u/62195352/CleverStyle%20CMS/module_Content_0.8.1+build-10.phar.php) - simple content functionality. May be used by other components or stand-alone
* [Cron 0.008](https://dl.dropbox.com/u/62195352/CleverStyle%20CMS/Cron_0.008.phar.php) - provides GUI for crontab, scheduled tasks
* [Deferred tasks 0.1.3+build-6](https://dl.dropbox.com/u/62195352/CleverStyle%20CMS/module_Deferred_tasks_0.1.3+build-6.phar.php) - deferred tasks allows other components to create tasks, that can be executed not immediately, but little bit later
* [Disqus 1.0.2+build-4](https://dl.dropbox.com/u/62195352/CleverStyle%20CMS/module_Disqus_1.0.2+build-4.phar.php) - integration of Disqus commenting service, adds comments functionality to other modules
* [Feedback 0.008](https://dl.dropbox.com/u/62195352/CleverStyle%20CMS/Feedback_0.008.phar.php) - simple feedback module, sends message to admin's email
* [HybridAuth 2.1.1-cs44](https://dl.dropbox.com/u/62195352/CleverStyle%20CMS/module_HybridAuth_2.1.1-cs44.phar.php) - module wrapper for [HybridAuth](https://github.com/hybridauth/hybridauth) library for integration with social networks and other services - authentication and contacts detection
* [OAuth2 0.035.1+build-39](https://dl.dropbox.com/u/62195352/CleverStyle%20CMS/module_OAuth2_0.035.1+build-39.phar.php) - provides realization of OAuth 2 authorization protocol (server side)
* [Photo gallery 0.028.0+build-33](https://dl.dropboxusercontent.com/u/62195352/CleverStyle%20CMS/module_Photo_gallery_0.028.0+build-33.phar.php) - simple photo gallery module, powered by Fotorama, Plupload and SimpleImage components
* [Plupload 2.1.1-cs4](https://dl.dropbox.com/u/62195352/CleverStyle%20CMS/module_Plupload_2.1.1-cs4.phar.php) - integration of [Plupload](https://github.com/moxiecode/plupload) for files uploading, adds files uploading functionality to other modules
* [Static pages 0.043.3+build-46](https://dl.dropbox.com/u/62195352/CleverStyle%20CMS/module_Static_pages_0.043.3+build-46.phar.php) - allows to create static pages like About page or pages without interface, for example for site owner verification

Plugins:
* [Admin default theme 0.005](https://dl.dropbox.com/u/62195352/CleverStyle%20CMS/Admin_default_theme_0.005.phar.php) - Forces default CleverStyle theme in all administration pages, that is helpful, because there is no need to adapt custom theme for admin panel
* [Fotorama 4.5.1-cs1](https://dl.dropboxusercontent.com/u/62195352/CleverStyle%20CMS/Fotorama_4.5.1-cs1.phar.php) - integration of [Fotorama](https://github.com/artpolikarpov/fotorama) jQuery gallery into CleverStyle CMS
* [SimpleImage 2.5.3-cs1](https://dl.dropboxusercontent.com/u/62195352/CleverStyle%20CMS/SimpleImage_2.5.3-cs1.phar.php) - integration of [SimpleImage](https://github.com/claviska/SimpleImage) class into CleverStyle CMS
* [TinyMCE 4.1.0-cs1](https://dl.dropbox.com/u/62195352/CleverStyle%20CMS/plugin_TinyMCE_4.1.0-cs1.phar.php) - integration of [TinyMCE](https://github.com/tinymce/tinymce) WYSIWYG Editor for providing simpler content editing

Themes:
* [DarkEnergy 1.1.1+build-4](https://dl.dropbox.com/u/62195352/CleverStyle%20CMS/theme_DarkEnergy_1.1.1+build-4.phar.php) - Dark theme used on CleverStyle.org
* [Tenebris 1.1.1+build-5](https://dl.dropbox.com/u/62195352/CleverStyle%20CMS/theme_Tenebris_1.1.1+build-5.phar.php) - Another dark theme designed by Dmitry Kirsanov

### TROUBLESHOOTING:

If instead of file downloading you see some weird symbols - make right mouse click on link and choose something like "Download as...".

If you get error like

	Parse error: syntax error, unexpected '~' in ../../CleverStyle_CMS.phar.php on line 123

This means you have old version of PHP, please upgrade to 5.4 or better to 5.5.
