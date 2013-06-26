So you've read up on your PHP now and understand some of the essential tools required to start developing a GetSimple plugin. Let's hop to it then!

Plugin structure

GetSimple plugins are stored in the /plugins directory of the installation. A well build plugin tends to be made up of the following files:

* A main PHP file (that has the hooks to the GetSimple API
* A corresponding folder that contains the necessary plugin files (php, css, javascript etc...)
  * A CSS folder for the sheetstyles
  * A JS folder for the Javascript
  * An IMG folder for the images
  * An INCLUDE folder for the extra PHP files
  * A LANG folder for the language files

So assuming that we have a plugin called 'dummy', our plugin structure might look something like this:

``` haxes
- dummy.php
- dummy(directory)
   - .htaccess (with one line: Deny from all)
   - css (directory)
      - .htaccess (with one line: Allow from all)
      - style.css
   - js (directory - houses any Javascript files you might need)
      - .htaccess (with one line: Allow from all)
      - script.js
   - img (directory - houses any images you might need (particularly for your CSS rules)
      - .htaccess (with one line: Allow from all)
      - add.png
      - delete.png
      - edit.png
   - lang (directory) 
      - .htaccess (with one line: Deny from all)
      - en_US.php
      - de_DE.php
      - it_IT.php
   - include (directory - houses any php files you might need) 
      - .htaccess (with one line: Deny from all)
      - dummy.class.php (main class that subsumes all of the necessariy includes)
      - admin.class.php (class for building admin-end functions)
      - display.class.php (class for displaying plugin content on the front-end (e.g. as pages))
```

Again, this is just an example structure that you may want to adopt.

Setting up your class

Main PHP file

Custom template displays