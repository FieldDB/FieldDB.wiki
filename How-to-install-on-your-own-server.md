If you're on this page, you probably want to set up iField to run on your own server. 

If you just want to use the app, you can [use the version on the server that we set up for you](http://fieldlinguist.com).

## Server requirement (Linux and Mac, (Windows TBA)) 

You need to have either Mac or Linux with the following installed:
* C++ compiler
* Git
* Praat (to run Prosody Aligner. If you don't user Prosody Aligner you don't need Praat) 
* HTK (to run Prosody Aligner. If you don't user Prosody Aligner you don't need HTK)
* ffmpeg
* sox
* LaTeX
* CouchDB
* ports 3001, 6984, 8136, 8146 open

If your server doesn't have C++ compiler or Git installed, the install script will ask you to install it/them. 

## How to install  

There are two install scripts in our [repository,] (https://github.com/OpenSourceFieldlinguistics/iField) one for Linux, one for Mac. Choose the relevant script for your machine. 

* Open the script file and click Raw. Copy the URL. 
* Open a terminal window and go to the folder where you want to install the app. Then type "wget" and paste the URL. It should look like this (here we are installing on Linux server): 

<pre>
 $ wget https://raw.github.com/OpenSourceFieldlinguistics/iField/master/install_linux_download_and_set_up_ifield_servers_for_new_developers_quick_start.sh
</pre>

* To run the script type "bash" then the script file name: 

<pre>
 $ bash install_linux_download_and_set_up_ifield_servers_for_new_developers_quick_start.sh
</pre>  

The install script creates a directory (folder) named "ifieldworkspace" and in there downloads and installs Mongo database, Node and the app itself. The script also turns them on.  


## How to configure CouchDB
* Create an administrator user name and a password and save them in your lib/couchkeys.js
* Set up https 

<pre>
$ nano /Users/sally_smith/Library/Application\ Support/CouchDB/etc/couchdb/local.ini 

[daemons]
httpsd = {couch_httpd, start_link, [https]}

[ssl]
cert_file = /Users/hisako/Documents/iField/ifield.crt
key_file = /Users/hisako/Documents/iField/ifield.key
</pre>

## How to turn it on
* Turn on CouchDB
<pre>
(On Mac, open the CouchDB App in the Applications folder)
</pre>


Everything should be running, open your browser at [https://localhost:3001 ](https://localhost:3001 ) 

(More details TBA, email us if you have questions)

## Windows How to install instructions

We don't reccomend developing on Windows. If you have experience developing on Windows you can probably figure it out yourself by looking at the [Linux script](https://github.com/OpenSourceFieldlinguistics/FieldDB/blob/master/install_linux_download_and_set_up_ifield_servers_for_new_developers_quick_start.sh) it has comments which tell you what it is doing. If you want to develop on Windows, and you have never developed software before we reccomend using [Ubuntu Linux](http://www.ubuntu.com/download) it is quite user friendly.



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
* Turn on iField
<pre>
 (Details TBA, we have never ran Node on Windows, but it is possible. If you figure it out, let us know.)
</pre>