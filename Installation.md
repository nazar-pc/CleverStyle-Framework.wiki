To install CleverStyle CMS you have to have installation package, which has extension **\*.phar.php**.

Latest build of installer may be found on [downloads page](https://github.com/nazar-pc/CleverStyle-CMS/wiki/Download-installation-packages) of this repository or you can [prepare your own](https://github.com/nazar-pc/CleverStyle-CMS/wiki/Installer-builder) installation package.

Put installer to the root directory of future website. And open this file from web browser.

For example:
* Installation package is **CleverStyle_CMS.phar.php**
* Placed in directory **/web/my.website/public_html**
* This directory corresponds to website domain **my.website**
* Open web browser and go to **http\://my.website/CleverStyle_CMS.phar.php**
* Fill several fields and click **Install**
* That's it! You have installed CleverStyle CMS

If you are using Nginx - here is [Nginx config sample](https://github.com/nazar-pc/CleverStyle-CMS/wiki/Nginx-config-sample) with necessary configuration for installation and usage.

### TROUBLESHOOTING:

If after successful installation you go to website and get *Internal Server Error* - most likely you have disabled "rewrite" module in Apache2 web-server.

On Ubuntu you can enable it by typing in terminal:
```bash
sudo a2enmod rewrite
```
If you are using shared hosting - ask support to enable `rewrite` module.

If after installation you see page without styles and JavaScript not working (page looks broken and sign in doesn't work) most likely you are using Apache2 and have in virtual host such line:
```
AllowOverride None
```
To get system working allow CleverStyle CMS override some parameter by changing above line to:
```
AllowOverride All
```