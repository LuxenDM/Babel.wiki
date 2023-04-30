Under normal functionality, when a new shelf is registered and books are created, these books are empty. As the mod requests line entries, the books are filled in based on the entry found in the book's INI file. Afterwards, if the same line is requested, Babel will instead use the local copy found in the book. This Caching procedure allows repeatedly accessed lines to be accessed much faster than reading from the INI file.

Babel also allows a feature to pre-cache books when they are added to a shelf. This feature is disabled by default, however; while it may improve access times at function call, it will drastically slow down the user's initial loading time, depending on their storage access speeds and the size of the books being precached. If this feature is enabled, then Babel will scan an entire INI file when creating a book and cache entries into memory, even if those entries won't be accessed. If enabled, Babel will report the time taken per book in milliseconds during this scanning process.

Enabling this feature is up to the end user. Below are some loading metrics taken from real devices using only Babel's EN, ES, FR, and PT books:

(to do!)