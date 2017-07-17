# Welcome to the moddir_autoindex wiki!

## What does it do?
moddir_autoindex works on base of the apache-module mod_dir to add an own autoindex-mechanism instead of mod_autoindex

## Why mod_autoindex has to be replaced?
Honestly? mod_autoindex is the most stupid peace of software I've ever seen from a professional software-developer.

Here is why:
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

The folder ___CGI__/moddir_autoindex/cgi-bin shall be served by cgi.
The folder ___CGI__/moddir_autoindex/Resources shall be served without cgi by the common webserver.

#### Step by step
1. open the apache-configuration file. If you use xampp it is located in xampp/apache/config/httpd.conf, if you use the common apache-server in linux it's located in /etc/apache2/config/httpd.conf or something like that (might depend on the distribution too).
2. search for ... 

More to be written ...