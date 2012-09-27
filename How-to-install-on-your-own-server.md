## How to build FieldDB  - Quick start

There are two scripts in our [repository,] (https://github.com/OpenSourceFieldlinguistics/FieldDB) one for Linux, one for Mac which will set up a "fielddbworkspace" for you where all your services can run as unprivileged users and where your logs will go. Choose the relevant script for your machine, and try to run it. It will tell you if your computer needs some dependancies (explained in the sections below).

* [Mac developer script](https://raw.github.com/OpenSourceFieldlinguistics/FieldDB/master/install_mac_download_and_set_up_fielddb_servers_for_new_developers_quick_start.sh)
<pre>
$ curl -O --retry 999 --retry-max-time 0 -C - https://raw.github.com/OpenSourceFieldlinguistics/FieldDB/master/install_mac_download_and_set_up_fielddb_servers_for_new_developers_quick_start.sh
$ bash install_mac_download_and_set_up_fielddb_servers_for_new_developers_quick_start.sh
</pre>
* [Linux developer script](https://raw.github.com/OpenSourceFieldlinguistics/FieldDB/master/install_linux_download_and_set_up_fielddb_servers_for_new_developers_quick_start.sh) 
<pre>
$ wget https://raw.github.com/OpenSourceFieldlinguistics/FieldDB/master/install_linux_download_and_set_up_fielddb_servers_for_new_developers_quick_start.sh
$ bash install_linux_download_and_set_up_fielddb_servers_for_new_developers_quick_start.sh
</pre>
  
The install script creates a directory (folder) named "fielddbworkspace" and in there downloads and installs Mongo database, Node the authentication service, the web server and the core client code. The script also tests your set up by turning on the auth service. If the scripts dont work on your machine, more details of the substeps for each substep are in the comments of the provided scripts, leave us a note in our issue tracker if you have questions. 


## More info - The details...

### This page is not for users

If you just want to use the app to enter data, you can [use the version on the server that we set up for you](http://fieldlinguist.com).

### This page is also not for interns or normal developers

If you just want to develop or modify code in the FieldDB client (ie, modifying the user interface) you dont need to set all this up. [You can just clone the project and load it as an Unpacked Chrome extension.](https://github.com/OpenSourceFieldlinguistics/FieldDB/issues/572)

### This page is for experienced linux/mac server admins

If you're on this page, you probably want to rebrand the Chrome Extension and set up the FieldDB webservices to run on your own server. Or you want to develop some webservices for FieldDB so you need to set them up on your local machine. 




## Server Requirements  

Below are text instructions for how to set up all the webservices. They are often out of date. We also made videos which might be easier to watch, and we have an entire set of issues which document these steps in [Milestone: Code Clean-up and Documentation for Future Devs](https://github.com/OpenSourceFieldlinguistics/FieldDB/issues?milestone=17&state=open). Once we have all the videos done in a rough draft form we will put a link to the playlist here. For now, try the scripts we have created...

### System

* Mac or Linux
* ports 3001, 6984, 8136, 8146 open

### Software dependancies Mac

You need to have following installed:
* Node.js binary v0.6.19. Try this or see google for the most recent Node.js instructions for your machine.
<pre>
http://nodejs.org/dist/v0.6.19/node-v0.6.19.pkg
</pre>
* Git version control software to download the code and let you keep it updated.
<pre>
http://git-scm.com/download/mac
</pre>
* Audio service's dependencies. Try this or see the [ProsodyLab Aligner project's instructions](https://github.com/kylebgorman/Prosodylab-Aligner).
<pre>
http://www.fon.hum.uva.nl/praat/download_mac.html
http://ffmpegmac.net/
http://sourceforge.net/projects/sox/files/sox/
Figure out how to install HTK from source http://htk.eng.cam.ac.uk/download.shtml
It probably requires download and installing XCode from the Apple store. http://itunes.apple.com/us/app/xcode/id497799835?ls=1&mt=12
</pre>
* CouchDB binary. Try this or see google for the most recent CouchDB instructions for your machine.
<pre>
https://github.com/downloads/cloudnode/couchdbx-app/CouchDB%20Server-1.2.0-20120614.zip
</pre>

### Software dependancies Linux

You need to have following installed:
* Node.js v0.6.19 or dependancies. Try this or see google for the most recent Node.js instructions for your machine.
<code>
$ sudo apt-get build-dep nodejs
</code>
* Git version control software to download the code and let you keep it updated.
<code>
$ sudo apt-get install git
</code>
* Audio service's dependencies. Try this or see the [ProsodyLab Aligner project's instructions](https://github.com/kylebgorman/Prosodylab-Aligner).
<code>
$ sudo apt-get install praat htk ffmpeg sox
</code>
* CouchDB v 1.2 or dependancies. Try this or see google for the most recent CouchDB instructions for your machine.
<code>
$ sudo apt-get build-dep couchdb
$ sudo apt-get install libcurl4-gnutls-dev libtool
</code>

If your server doesn't have C++ compiler or Git installed, the install script will ask you to install it/them. 



## Get security certificates for your domain

* You can get free certificates here: TBA
* Save them as fielddb_production.key fielddb_production.cert in $HOME/fielddbworkspace/
* Then run the script we provide to "install" your certificates on the webservices.
<code>
$ TBA
</code>

## How to turn it on

* Run the script we provide
<code>
$ TBA
</code>
* Set up a crontab if you want the fielddb services to turn on when the machine reboots
<code>
$ TBA
</code>

Everything should be running, open your browser at [https://localhost:3001 ](https://localhost:3001 ) 


## Windows instructions

We don't reccomend developing or running a production server on Windows. It is theoretically possible. If you have experience developing on Windows you can probably figure it out yourself by looking at the [Linux script](https://github.com/OpenSourceFieldlinguistics/FieldDB/blob/master/install_linux_download_and_set_up_ifield_servers_for_new_developers_quick_start.sh) it has comments which tell you what it is doing. If you want to develop on Windows, and you have never developed software before, we recommend not trying to learn how to develop on Windows since most instructions for the software FieldDB uses, are for a variety of Linux or Mac. You can try using [Ubuntu Linux](http://www.ubuntu.com/download) it is quite user friendly and it can run inside your Windows system.

### A rough outline of the steps:

* Install node.js and NPM: Instructions here: http://nodejs.org/#download
* Install CouchDB: Instructions here: http://guide.couchdb.org/draft/source.html
* Install MongoDB: Instructions here: http://www.mongodb.org/downloads
* Clone the project 
* Install the project's dependancies
<pre>
  (Details TBA, we have never ran Node on Windows, but it is possible. If you figure it out, let us know.)
</pre>

## Windows How to turn it on 
* Turn on CouchDB
<pre>
(Details TBA, we have never ran Couchdb on Windows, but it is possible. If you figure it out, let us know.)
</pre>
* Turn on MongoDB
<pre>
 (Details TBA, we have never ran Mongodb on Windows, but it is possible. If you figure it out, let us know.)
</pre>
* Turn on FieldDB
<pre>
 (Details TBA, we have never ran Node on Windows, but it is possible. If you figure it out, let us know.)
</pre>