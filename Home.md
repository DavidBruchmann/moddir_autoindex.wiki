# Welcome to the moddir_autoindex wiki!

## What does it do?
moddir_autoindex works on base of the apache-module mod_dir to add an own autoindex-mechanism instead of mod_autoindex.  
Required are the modules `mod_dir` and `mod_alias`.  
Most verification is done without regular expressions and only rarely done on folders but on files.  
Included is a function to fetch regularly a list mime-types from the server of the Apache-foundation.  
Still a lot of things are configurable, so the final output can be adjusted to many different needs.

## Why mod_autoindex has to be replaced?
mod_autoindex is a quite under-developed module for a professional software-foundation, even already old it lacks still profound configuration options.  

Here the explanation why mod_autoindex is not sufficient for me:  
Having these files:

`example1.com`
`example2.de`

And having these folders:

`domain1.com`
`domain2.de`

then it's impossible to tell mod_autoindex by configuration that the description for the file-suffixes de and com never shall be shown for the folders but only for the files.  
Also if you configure a description for the suffix ps, it is shown for anything that has a dot and a word afterwards with the letters ps, can be "psychology" or anything else.  
Also the perl-modul as replacement for mod_autoindex seems jumping in the same river, it has a few improvements but if the module-description is sufficient (I never tried it) the basic faults are not fixed. Even perl is the mother of regex ...

## Download
Currently only direct download or cloning is supported.  
Consider perhaps also to download or clone this wiki.  

## Installation
### Prerequisites:
* The setup might be a bit uncommon because it has several targets:
1. executing code as cgi-script
2. implementing files like stylesheets and icons which usually are not served by cgi but tried being executed.
3. icons are not part of this repository at this time and the common icon-folder of the apache-installation can be used.
4. This whole repository shall be in one main-folder without need to move or separate any things for installation and usage.
5. There exists a folder cgi-bin/php, the idea was that it might be desired perhaps still to add perl, python or some other code there which could be separated then in corresponding folders.
* Installation might be a bit difficult but I explain it as good as possible and in general it's not a big issue to change something and start the webserver again, to see if it's running then. All in all every step is quite simple, just the uncommon all-in-all solution might be a bit confusing in the beginning.
### The solution:
This repository shall be placed in a folder that is configured only partially as cgi-folder for Apache.
To not confuse with the common cgi-folder `cgi-bin`, a further folder can be created for mixed content (cgi and non-cgi).
In general it's not required that this folder is located in the general web-directory, so feel free to place it wherever you want. This folder is named here `___CGI___` and that's exactly the name for it I'm using, but you can replace it by "cgi-sites" or "whatever-you-want".

This is the desired structure:

    ___CGI__
        moddir_autoindex
            cgi-bin
                ...
            Resources
                ...

The folder `___CGI__/moddir_autoindex/cgi-bin` shall be served by cgi.  
The folder `___CGI__/moddir_autoindex/Resources` shall be served without cgi by the common webserver.  

#### Step 1, the Apache-Configuration
1. open the apache-configuration file. If you use xampp it is located in `xampp/apache/config/httpd.conf`, if you use the common apache-server in linux it's located in `/etc/apache2/config/httpd.conf` or something like that (might depend on the distribution too).
2. search for `<IfModule alias_module>` (might be in the file itself or in an included file).
3. Add the following line in that block:  
  `Alias /moddir_autoindex/Resources/ "/___CGI___/moddir_autoindex/Resources/"`  
  Consider to adjust the second part `"/___CGI___/moddir_autoindex/Resources/"` fitting to the path you've chosen.  
4. Add also the following line in the same block:  
  `ScriptAlias /moddir_autoindex/cgi-bin/ "/___CGI___/moddir_autoindex/cgi-bin/php/"`  
  Consider to adjust the second part `"/___CGI___/moddir_autoindex/cgi-bin/php/"` fitting to the path you've chosen.
5. Search for the line starting with `DirectoryIndex` and add the follwing line to the end:  
  `/moddir_autoindex/cgi-bin/index.php`  
  The whole line could look like this then:  
  `DirectoryIndex index.php index.html index.htm /moddir_autoindex/cgi-bin/php/index.php`  
  If you never want to execute any files unless called explicitly then just write:  
  `DirectoryIndex /moddir_autoindex/cgi-bin/php/index.php`  
6. look if you find a line like this:  
  `Include conf/extra/httpd-autoindex.conf`
  If yes comment it out by adding a hash (#) in the beginning.
7. Open the file `conf/extra/httpd-autoindex.conf` and search for a block like this (important for recognition is `/icons/`, the path before can vary):  
  ```
      Alias /icons "/xampp/apache/icons"
      <Directory "/xampp/apache/icons">
          Options Indexes MultiViews
	      AllowOverride None
              Require all granted
      </Directory>
  ```
8. copy the block and add it the the file httpd.conf (the first file you were working on).  
  If you want to use the same icon-folder for several server-installations you can adjust the block to link to a icon-folder in the common htdocs-directory or in the folder `___CGI___` like below. Surley you've to create then that folder and provide the required icons there. "Required" depends on your own configuration which icons have to be served, more about it later, but for start you just can copy the icons from the folder `/xampp/apache/icons` in that directory:
  ```
      Alias /icons "/___CGI___/apache/icons"
      <Directory "/___CGI___/apache/icons">
          Options Indexes MultiViews
	      AllowOverride None
              Require all granted
      </Directory>
  ```  
9. Furthermore the directories inside the folder moddir_autoindex need to be accessible:

```
<Directory "/___CGI___/moddir_autoindex/cgi-bin/php/">
    AllowOverride All
    Options None
    Require all granted
</Directory>  ```  

<Directory "/___CGI___/moddir_autoindex/Resources/">
    AllowOverride All
    Options None
    Require all granted
</Directory>
```  
10. Now you can restart the web-server and browse to a page where you know there is no index-file like `index.html` or `index.php`.  
11. If you get an error-page or another kind of unknown page shown, you're on a good way as there are still some more things to adjust. Primary is important now that any error is coming from a cgi-script and not based on the new server-configuration. If you get errors shown feel free to report them here on [issues](https://github.com/DavidBruchmann/moddir_autoindex/issues).
#### Step 2, the Configuration of the new autoindex

More to be written ...

## TODOs
-----
* Optional Login to see more options like server-info, server-status and project-info:  
https://stackoverflow.com/questions/34168295/optionally-pass-remote-user-to-application  
* See also at [issues](https://github.com/DavidBruchmann/moddir_autoindex/issues) about planned features. You can upvote or comment on issues to express your desire or need, feedback of this kind lets me proceed with some focus. Pullrequests or new issues are welcome too.