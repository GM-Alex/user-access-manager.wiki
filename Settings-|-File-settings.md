# File settings

Here you setup the behaviour of the file handling by the user access manager.

## Available options

* Lock files
  * If you select "Yes" all files will locked by a .htaccess file and only users with access can download files. Otherwise the User Access Manager will not control the access to your files.
* Download type
  * Available options are XSendfile (recommended). Needs to be activated at your server, if it's not activated it will be "grayed out", see XSendfile section below for more information.
  * fopen, uses PHP fopen
  * Normal, uses PHP readfile
* Inline file types
  * These files (comma separated) will be shown within the browser window and not downloaded (images are always inline), (Default: `pdf`)
* No access image type
  * Default will use the default lock image of the User Access Manager, if you choose "Custom", please specify the full path to your image.
* Use custom file handling file
  * Selecting "Yes" will allow you to use your own config file. Which can be entered at `Custom file handling file`
* Custom file handling file
  * Only available if you have set `Use custom file handling file` to `Yes`. Edit this content if you are using the custom file handling file setting.
* Locked directory type
  * "Wordpress" will only lock files handled by the wordpress media manager (recommended), but the path structure must be the default one (`YOURDOMAIN/uploads/YEAR/MONTH/FILENAME`). 
  * "All" will lock all files at the upload directory
  * "Custom" will use a custom string
* Locked file types
  * Lock all files, type in file types which you will lock if the post/page is locked or define file types which will not be locked. Note: If you have no problems use all to get the maximum security.
  * File types to lock default is `zip,rar,tar,gz`
  * File types not to lock default is `gif,jpg,jpeg,png`

## XSendfile

This will speed up the file handling and is recommended for all users. The project page of xsendfile can be found here: [https://tn123.org/mod_xsendfile](https://tn123.org/mod_xsendfile) If you are not managing your server please ask your hoster to install it for you.