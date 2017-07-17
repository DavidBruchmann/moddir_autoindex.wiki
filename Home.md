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
### The solution:
This repository shall be placed in a folder that is configured only partially as cgi-folder for Apache.

More to be written ...