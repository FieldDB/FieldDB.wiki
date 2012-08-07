If you're on this page, you probably want to set up iField to run on your own servers. If you just want to use it, you can [use the version on the server that we set up for you](http://ifield.fieldlinguist.com).

# Linux instructions

* Install node.js and NPM: Instructions here: http://nodejs.org/#download
* Install CouchDB: Instructions here: http://guide.couchdb.org/draft/source.html
* Install MongoDB: Instructions here: http://www.mongodb.org/downloads
* Clone the project 
* Turn on CouchDB
* Turn on MongoDB
<code>
 $ cd ~/Downloads/mongodb-osx-x86_64-2.0.6/bin/ 

 $ sudo ./mongod
</code>
* Turn on iField
<code>
 $ cd ~/Downloads/iField

 $ bash startifield
</code>
Everything should be running. (More details TBA)