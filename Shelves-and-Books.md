As described on the home page, Babel separates the individual mods and their translations into individual locations, referred to as Shelves and Books.

A Shelf is a mod's unique area where books are stored.

A Book is one of the languages a mod supports.

The reason that things are separated is due to how Babel works: it doesn't do ANY translating on its own. As such, while a single word usually only has one translation when on its own, the positioning and even what word to use may be very different in the context of different sentences. Because of this, by separating every mod's table of output, Babel will not be mixed up even if two mods reference the same string. Also, since translation is an art, the "quality" of a translation is completely subjective.

***
Mods can use the babel.register() function to create a shelf and load a series of books right away. After that, more books can be added to that shelf using the babel.add_new_lang() function. Mods are encouraged to provide a method for external patches to access their Shelf ID and/or add books themselves, but this is not necessary to use Babel's functionality. 