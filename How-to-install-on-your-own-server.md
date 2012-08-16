If you're on this page, you probably want to set up iField to run on your own department's server(s). 

If you just want to use it, you can [use the version on the server that we set up for you](http://fieldlinguist.com).

## Linux/Mac How to install instructions

* Install node.js and NPM: Instructions here: http://nodejs.org/#download
* Install CouchDB: Instructions here: http://couchdb.apache.org/
* Install MongoDB: Instructions here: http://www.mongodb.org/downloads
* * Move the folder to Applications (on Mac)
* * Create a database directory
<pre>
 $ sudo mkdir /data
 $ sudo mkdir /data/db
</pre>

* Clone the project 
<pre>
 $ cd ~/Downloads
 $ git clone https://github.com/iLanguage/iField.git
</pre>
* Install the project's dependancies
<pre>
 $ cd ~/Downloads/iField
 $ ./install
</pre>

## How to configure CouchDB
* Create an administrator user name and a password and save them in your lib/couchkeys.js
* Set up https 

<pre>
$ nano /Users/sally_smith/Library/Application\ Support/CouchDB/etc/couchdb/local.ini 

[deamons]
httpsd = {couch_httpd, start_link, [https]}

[ssl]
cert_file = /Users/sally_smith/Documents/iField/ifield.crt
key_file = /Users/sally_smith/DOcuments/iField/ifield.key
</pre>

## How to turn it on
* Turn on CouchDB
<pre>
(On Mac, open the CouchDB App in the Applications folder)
</pre>
* Turn on MongoDB
<pre>
 $ cd /Applications/mongodb-osx-x86_64-2.0.6/bin/ 
 $ sudo ./mongod 
 ....
 waiting for connections on port 27017
</pre>
* Turn on iField
<pre>
 $ cd ~/Downloads/iField
 $ node app.js
 ....
 Listening on 3001
</pre>

Everything should be running, open your browser at [https://localhost:3001 ](https://localhost:3001 ) 

(More details TBA, email us if you have questions)

## Windows How to install instructions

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