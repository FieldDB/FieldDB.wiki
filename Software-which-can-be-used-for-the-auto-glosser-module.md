We want to keep the database app very simple, but we also want it to make our lives easier, like automatically guessing glosses and providing options that are predicatble etc.

The best way to achieve this is to plan that the morpheme lexicon (with its allomorphs, and subcategorization, and other info that would be useful to automatiically gloss) is a seperate component, which will evolve outside this project. This way, anyone's morphological analayzer/glosser could get plugged in.

To achieve this modular approach, we have defined the interface with the morpheme lexicon, in the first iteration, these functions won't be particularly useful, most importantly they shoudnt make a users life more difficult by trying to help.

If someone wants to create a plugin which uses their morpheme lexicon implementation, they implement the interface functions that we declare


# Existing Software to investigate creating plugins
* http://www.robertmunro.com/
* http://www.coli.uni-saarland.de/~apalmer/