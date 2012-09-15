If you're on this page, you probably want to rebrand the Chrome Extension and set up the FieldDB webservices to run on your own server. 

If you just want to use the app to enter data, you can [use the version on the server that we set up for you](http://fieldlinguist.com).

## Server requirement (Linux and Mac) 

You need to have either Mac or Linux with the following installed:
* C++ compiler
* Git
* Praat (to run the ProsodyLab's Aligner or the Language Learning Android App maker. If you don't plan to let users build language learning apps, or auto-generate audio transcriptions you don't need Praat) 
* HTK (to run the ProsodyLab's Aligner. If you don't use Prosody Aligner you don't need HTK)
* ffmpeg (to run the ProsodyLab's Aligner or the Language Learning Android App maker. If you don't plan to let users build language learning apps, or auto-generate audio transcriptions you don't need FFMpeg) 
* sox (to run the ProsodyLab's Aligner or the Language Learning Android App maker. If you don't plan to let users build language learning apps, or auto-generate audio transcriptions you don't need Sox) 
* LaTeX
* CouchDB
* ports 3001, 6984, 8136, 8146 open

If your server doesn't have C++ compiler or Git installed, the install script will ask you to install it/them. 

## How to install  

There are two install scripts in our [repository,] (https://github.com/OpenSourceFieldlinguistics/FieldDB) one for Linux, one for Mac. Choose the relevant script for your machine. If the scripts dont work on your machine, more details of the substeps for each substep are in the comments of the provided scripts, leave us a note in our issue tracker if you have questions. 

* [Mac developer script](https://raw.github.com/OpenSourceFieldlinguistics/FieldDB/master/install_mac_download_and_set_up_ifield_servers_for_new_developers_quick_start.sh)
<code>
$ curl -O --retry 999 --retry-max-time 0 -C - https://raw.github.com/OpenSourceFieldlinguistics/FieldDB/master/install_mac_download_and_set_up_fielddb_servers_for_new_developers_quick_start.sh
$ bash install_mac_download_and_set_up_fielddb_servers_for_new_developers_quick_start.sh
</code>
* [Linux developer script](https://raw.github.com/OpenSourceFieldlinguistics/FieldDB/master/install_linux_download_and_set_up_fielddb_servers_for_new_developers_quick_start.sh) 
<code>
$ wget https://raw.github.com/OpenSourceFieldlinguistics/FieldDB/master/install_linux_download_and_set_up_fielddb_servers_for_new_developers_quick_start.sh
$ bash install_linux_download_and_set_up_fielddb_servers_for_new_developers_quick_start.sh
</code>
  
The install script creates a directory (folder) named "fielddbworkspace" and in there downloads and installs Mongo database, Node the authentication service, the web server and the core client code. The script also tests your set up by turning on the auth service.  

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


## Windows How to install instructions

We don't reccomend developing or running a production server on Windows. If you have experience developing on Windows you can probably figure it out yourself by looking at the [Linux script](https://github.com/OpenSourceFieldlinguistics/FieldDB/blob/master/install_linux_download_and_set_up_ifield_servers_for_new_developers_quick_start.sh) it has comments which tell you what it is doing. If you want to develop on Windows, and you have never developed software before, we recommend not trying to learn how to develop on Windows since most instructions for the software FieldDB uses, are for a variety of Linux or Mac. You can try using [Ubuntu Linux](http://www.ubuntu.com/download) it is quite user friendly.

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