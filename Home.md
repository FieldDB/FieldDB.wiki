Welcome to the FieldLinguistics Database Project!

# Description

The FieldLinguistics Database Project is aimed at providing fieldlinguists with an app where they can enter and store linguistic data, customized to the needs of fieldLinguists.  Out in the field with no internet? The application is suitable for offline use.  In a field methods class collaborating with other linguists? THe application is designed to make data syncable and sharable with your team members.  Recording your data? Drag and drop the audio file with the datum? Need to compute the semantic composition? You can add a field with the semantic details in lambda calculus.  There are many more features, in a very simple and intuitive interface designed for linguists by linguists. 

# How to install
* [Android Market/Google Play](https://play.google.com/store/search?q=fieldlinguistics&c=apps)
* [Chrome Store](https://chrome.google.com/webstore/detail/niphooaoogiloklolkphlnhbbkdlfdlm?utm_source=chrome-ntp-icon)
* [Online](http://fieldlinguist.com)

# Features
 For more formal details, please see the [[Software Requirements Specification]].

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


# Team
* Alan Bale (McGill, Concordia)
* M.E. Cathcart (iLanguage Lab)
* Gina Cook (iLanguage Lab)
* Jessica Coon (McGill)
* Theresa Deering (iLanguage Lab)
* Yuliya Manyakina (Concordia)
* Hisako Noguchi (Concordia)
* Robert Henderson (UC Santa Cruz)


# References 
* [[Similar Software for Fieldlinguistics]]
* [[Similar Software for sharing data]]
* [[Software which can be used for the Auto Glosser Module]]
 
# Software Documentation

[[Software Design Document]]

* [Module Documentation](http://redmine.ilanguage.ca:8080/job/Drag-and-Drop-FieldLinguistics/javadoc/?)
* [Module Tests](https://github.com/mecathcart/Drag-and-Drop-FieldLinguistics/tree/master/tests)

[[Software Requirements Specification]]

# Funding
We have some small funding TBA

# License 

This project is released under the [Apache 2.0](http://www.apache.org/licenses/LICENSE-2.0.html) license, which is an very non-restrictive open source license which basically says you can adapt the software to any use you see fit.