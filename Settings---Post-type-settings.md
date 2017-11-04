# Post type settings

Here you can setup the behavior of posts.

## Object type

All post types are listed here, for example Posts, Pages or Media. `Default` are the settings for all post types which have the option `Use default settings for Posts` set to `Yes`.

## Available options

* Use default settings for _Post Type_
  * Not available for the `Default` `Object Type`. If selected the settings form the default type will be used.
* Hide complete   
  * Selecting "Yes" will hide the post completely if the user has no access.
* Hide title     
  * Selecting "Yes" will show the text which is defined at "Title" if user has no access.
* Title	
  * The title of the post if `Hide title` is set to `Yes` and the user has no access (Default: ´No rights!´)
* Content	
  * The content of the post if  the user has no access (Default: ´Sorry you have no rights to view this entry!`) You can add an login-form by adding the keyword [LOGIN_FORM]. This form will shown on single post, otherwise a link will shown.
* Hide comments
  * Selecting "Yes" will show the text which is defined at "%s comment text" if user has no access.
* Comment text	
  * The comment content of the post if `Hide comments` is set to `Yes` and the user has no access (Default: ´Sorry no rights to view comments!´)
* Lock comments
  * Selecting "yes" allows users to comment even if the content is locked
* Show Posts content before <!--more--> tag
  * Only available for `Posts`. Shows the Posts content before the <!--more--> tag and after that the defined text at "Posts content". If no <!--more--> is set the defined text at "Posts content" will shown.