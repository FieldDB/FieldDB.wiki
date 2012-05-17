# Functional Requirements

Functional requirements are buttons and features that do something for the user. 

* The system shall *allow for data entry* like all other fieldlinguistics databases.
* The system shall allow **Drag and drop audio** to attach audio to your data.
* The system shall **insert IPA**
* The system shall **support Hotkeys** and keyboard short cuts for common tasks.
* The system shall **import .csv**
* The system shall **import ELAN**


# Non-Functional Requirements

Non-functional requirements are where most existing fieldinguistics database applications fall short.

* The system shall be **user friendly**
* The system shall be **cute** so that the users feel like entering data, instead of procrastinating.
* The system shall be **designed for search** as this is one of the most important tasks that a fieldlinguist needs to do. The search needs go far beyond traditional string matches and database indexes. We need to see data in context, and the search must attempt to make this possible. 
* The system shall be **OpenData enabled.** Corpora often contain sensitive information, informant stories and other information which must be kept confidential. Having confidential data in plain text in a corpus forces the entire corpus to be kept confidential. The system shall encrypt confidential data and store the data in the corpus encrypted. To access the plain text the user must log in and use their password to decrypt the data. This design has important ramifications for exporting data, and for editing the data outside the app. 
* The system shall work **offine.** Running a webapp offline has important consequences for how data is stored, and how data is retrieved, and how much data can be used while offline. Most browsers have limits on the amount of data a webapp can store offline. By delivering a version of the app in a Chrome Extension (which has permission to have unlimited storage) the user will be able to have a significant portion of their data at their finger tips, whether in the Metro, in the field, in a park or in a country where wifi is not common, which is commonly the case for where we do our field work. 
* The system shall store data in **Unicode** encoding problems and loosing our data should be behind us in the days of unicode, however many existing fieldlinguistics databases were built in programming languages that didn't support unicode, so the unicode support was dangerously fragile. 
* The system shall be **simple**. The system is not designed to replace complicated databases. It is designed to replace Word Documents or LaTeX documents, which is a very common way to store data because it requires no training, and takes no time to maintain. 
* The system shall be **theory free** The system will not include categories or linguistic frameworks or theoretical constructs that must be tied to the data, however the system will make it possible for the team to set their own categories and thus tie theoretical constructs they are investigating to their data. This is a different approach to many Corpus databases which are motivated by typologies and language counting which place a large data-entry burden on the user, rather than letting the user gradually constrain their data entry conventions over time. 
* The system shall be **collaborative** The system shall have users and teams, and permissions for corpora which will ensure that data can be safely shared and edited by multiple users. 
* The system shall run on **touch devices** Touch tablets are one of the easiest tools to carry to the field, they have a long battery life, they can play videos or show images for the informant to elicit complicated contexts (such as quantification and scope), they permit recording audio and video and direct publishing to YouTube or other service. Android tablets are particularly easy to program and thus integrate the microphone directly into the database. 
* The system shall be **smart** The system shall try to guess what users do most often, and automate the process for them. Most importantly, predictable glossing information should be automated. 


// # Features
// For more formal details, please see the [[Software Requirements Specification]].

* simple and easy on the eyes.
* friendly (the software needs to be localizable, it will start in English, French and Spanish since we will be launching it in Guatemala)
* collaborative (need teams and users, also informants should be able to help document their own language.)
* make your own lines (have a design page so they can set their lines and add new ones, and change the order, and decide which lines are rare)
* tags (have tags and be able to use the tags for search, mostly for "constructions" like "passives" or other things that  may or may not really exist but have been used in the literature. Can also be used for phonetic features such as coronal.)
* search (progressive search, intersect and union search)
* unicode (all the pages are unicode, technically all the input data will be unicode automatically. needs testing..will have to support scripts in all the world languages)
* ipa (we really need ipa support, but the ipa keyboard is tricky, this needs looking into, also will be automating TIPA so users mark up certain characters without changing keyboards, and making it LaTeX compatible)
* offline (use local storage in the chrome extension, sync when the user clicks sync, in later iterations, try to sync in other ways)
* anywhere (need teams and users, and a central server to server the various browsers, chrome is supported, but others like Opera and Safari will work)
* smart (we will set up the logic for the software to guess morphological parsing, and glosses, this should be a plugin so that the "smart" can be from anyone's existing morphological parser)
* import .csv (it will be super useful to import csv data sets while testing and developing so that we dont have to enter data manually to test the system)
* export into .csv, wiki and LaTeX.
