Outline

Abstract

Intro

Background

to do: consult references from CAML 2012

Methodology


## identify potential corpora or sources (done)

there are a few existing corpora for inuktitut. The hansard corpus, which is parliamentary proceedings translated into inuktitut and inuit-magazine, a trilingual collection of diverse texts and the inuktitut bible (published in 2012)

### Hansard
### Inuktitut magazine
### Bible


## select one and build a corpus (done)

we selected the Bible as it was by far the largest corpus and contained many parables, rich in the grammatical phenomena we are investigating (Henderson 2013).

## identify grammatical phenomena (scope, ergativity etc.)

before building a corpus, it is important to understand what sort of corpus will provide what sort of grammatical phenomena. 

Agreement 
* create a script which can generate a count of occurances for agreement morphemes in x language. 
  * input: is a table of morphemes which should have the counts filled in. 
  * output: the same table, with raw frequency counts 
  * why: this can be used to get a sense for whether or not a corpus could be useful for a researchers interest in y and z agreement

Reported Speech
* create a script which can extract a list of data which has reported speech. 
  * input: roots which are verbs of saying (?)
  * output: a data list of examples with reported speech (?) and a count of occurrences for each root?
  * why: reported speech is pretty common in written text, and generally implies the sentences have embedding, and could have some interesting scope interactions across clauses, in computational linguistics reported speech can help identify facts vs hearsay, which can be more valuable in text summarization (see Bergler http://users.encs.concordia.ca/~bergler/publications.html) 

Negation
* create a script which can generate a list of data which has negation.
  * input: morphemes which indicate negation might be present (can include NPIs, not just negation heads)
  * output: a data list of examples with negation (?) and a count of the occurrences of each morpheme?
  * why: negation can be used to investigate scope, and effects of upward and downward entailing contexts. useful for both theoretical linguistics, and sentiment analysis in NLP

Light Verbs
* create a script which can generate a list of data which has light verbs.
  * input: light verb morphemes
  * output: a data list of examples with light verbs (?) and a count of the occurrences of each morpheme?
  * why: light verbs are common in languages where nouns and adjectives can be used as verbs. they are a way also for borrowed words (from the dominiate langauge such as spanish or english) can be incorporated into a vocabulary by bilinguals to expand their vocabulary and permit them to speak in their language in more contexts. 

Pro-drop
* write a script which can generate a list of data which has prodrop.
  * input: a list of pronouns, or morphemes or other indicators of an NP being present 
  * process: identify clauses (very hard) which lack any of the above list
  * output: a data list of examples
  * why: pro-drop is a classical aspect of many early linguistics papers. 

Ergativity 
 * use the above agreement script but only get the results for  markers relevant to ergativity
 * write another script which looks for these markers in context 
  * input: a list of morphemes
  * output: a data list of examples, classified/tagged as ergative and non?
  * why: ergativity is a popular topic in many linguistics papers, it is different from nominative accusative so its important that all undergrads understand different flavours of case systems

  * [[Inuktitut Ergativity investigation]] 

1. Moods

issue: there are a large amount of moods. We need to focus on one or two, otherwise we will get too much background noise.
punga/vunga (greenlandic) 

Solution: focus on indicative and participial declarative
p/v indicative
t/j: participial declarative
followed by u (intransitive) / a (transitive)

(indicative is more common in Québec than participial declarative, and we are dealing with a nunavut/nunavik dialect)

jada/junga/panga (common agreement endings)

2. verb roots (always first morpheme of word; no prefixes)

 issues: 

a) noun (etc.) incorporation (no ergative case)

b) last consonant of root might be deleted/assimilated (e.g. uqarpaa/uqaqpaa)

Solutions: 

a) we need to use verbs describing actions

b) search entire root, then root without last consonant

3. Ergative vs antipassive

Ergative:

- case that displays a marked agent (-p; ergative) of a transitive verb (usually combined with the obligatory absolutive case)

noun + -p ... V + jaa/janga etc ... (Obj * #/t (plural), absolutive)

Antipassive: 

-type of grammatical voice for intransitive verbs with agents in subject position (absolutive), and an object with oblique case (or no object), usually only with agent agreement features 

-verbal root(usually 2 syllables) +  si ... object+mik/vuk 
         

look at verbs: kill = Inuarpaa (he killed him), stab, eat, burn, speak to 

look of antipassive si (NOT sima, but look for sima)


To do:

1. draft: methodology
MAKE SECTION ABOUT WHAT ISSUES ARISE IN ERGATIVE/ANTIPASSIVE
ergative/antipassive ... what are they, what do they look like

what is my research question? (when are those two cases used? Can I confirm Alana?)
send work by 4.10 


To read:

Bettina Spreng "Antipassive morphology and case assignment in Inuktitut"

walls anti-passive section
Sentiment
* write a script which can generate a list of examples with a clear sentiment for tagging
 * input: a list of morphemes with positive sentiment, a list of morphemes with negative sentiment
 * output: a list of data, automatically tagged for sentiment
 * why: sentiment is a very popular topic in NLP nowadays (twitter and reviews for brands or restaurants) 

Part of Speech Tagging
* write a script that adds a POS to known words
 * input: a list of morphemes/words with their POS
 * output: a list of data which has been automatically tagged for POS
 * why: Part of speech tagging is the input to many other tasks in natural language processing. but this is mostly an artifact that most systems were designed to work on English, where nouns and verbs are ambigous. The distinction between noun and verb in Inuktitut is not particularly hard to derive from the surface, so a part of speech tagger for Inuktitut would either be very easy, or tag for something more useful such as main verb (he did it), vs verb used as a modifier (he who has done it). the main goal of this would be to prove that POS is not a universal task for all corpora.

Adjectives
* write a script which tags adjectives
 * input a list of adjectives
 * output a list of data which has been automatically annotated for the adjectives
 * why: adjectives have been claimed to not be different from verbs in Inuktitut.

Scrambling
* write a script which detects scrambling
 * input: ?
 * output: a list of data automatically tagged as scrabbled or non-scrambled
 * why: scrambling is a classical aspect of many early linguistics papers. 

Degree of polysynthesis
* write a script which detects how polysynthetic an utterance is
 * input: ?
 * process: count the number of clauses?
 * output: a list of data automatically tagged with a polysentheiss score 
 * why: languages like Inuktitut, when spoken, often use post-bases to add more meaning to a root. but when written or spoken in formal contexts (radio-speech or live translation) they look a little more like english where modification can be tacked on with extra clauses. this is an indirect measure of how natural the corpus is, and how much stock we put in the data it contains. 

Allomorphy
* write a script which attempts to reverse allomorphy
 * input: the corpus
 * process: gather a frequency count of phonotactic combinations (trigrams), then as a human look at them to identify where there is too much systematicity to be purely lexical (ie, some sort of phonological or morphophonological process is going on)
 * why: without this, it will be almost impossible to find morphmemes in inuktitut. the writing system is surface level, so the only way to automatically segment words into morphemes is to have some sort of pre-processor which can suggest that there is a boundary there, using phonotactics.  
   


##  annotate a selection of the corpus

we are crowd-sourcing 5 people to annotate 5 sentences each using lingsync and the Spalding dictionary
(25 sentences is approximately enough for the app to start segmenting by itself. We are feeding the sentences to the app as training material to make the app learn how to segment automatically. This is called boot-strapping.)

http://www.inuktitutcomputing.ca/Spalding/index.php?lang=en#suginngilaa (Spalding)

## search the corpus for grammatical phenomena

using lingsync online, we searched for ergative morphemes to identify data containing ergativity etc.

## identify the data to be tagged (Richard)
##  use selected data to elicit more relevant data
##  annotate relevant data
##  and repeat all of the above ...
# References
* Henderson
* Farley
* Hansard