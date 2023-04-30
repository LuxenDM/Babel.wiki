* babel.register(string language_path, table supported_languages) -> string shelf_key

Creates a new shelf and initializes books based on the supported_languages table. 
> language_path should be a folder path where all of your mod's INI files are located, for example: `plugins/Babel/lang/`
> Do not forget to add a / to the end of the language_path string like shown above!
> 
> supported_languages should be a numerically indexed table of languages. Remember that languages in Babel are their language codes; for instance, English is 'en'. 
> If you are supporting something that isn't an actual language (for example, EDIT's Kinggers English), it should be referenced by the language its based on, a hyphen, then the unique name. For the example, it would be en-edit.
> To support English, Spanish, French, and Portuguese, you would use the following table: `{'en', 'es', 'fr', 'pt'}`. These would corrospond to your language_path + <language> + ".ini" files.
> 
> you should store your shelf_key in your mod locally, as it is necessary for fetching lines from your supported languages or adding new books to your shelf. The shelf key is an LME generate_key string. If the shelf failed to create, false is returned instead.

***

* babel.add_new_lang(string shelf_id, string language_path, string language_code) -> boolean success

Adds a new book to an existing shelf
> shelf_id corresponds to the shelf created with babel.register()
> 
> language_path should be formatted the same as described in babel.register(), but doesn't have to be the same as what was used there.
> 
> language_code is the single language to add. Unlike babel.register(), you cannot add languages in series without calling add_new_lang multiple times. You shouldn't NEED to do this, anyways.
> 
> success is true if the operation completed successfully, false if otherwise (did you format things correctly? Does the file exist?)

***

* babel.fetch(string shelf_id, number line_id, string default_value) -> string output

Requests a string from the book corresponding to the user's preferred language.
> shelf_id corresponds to the shelf created in babel.register
> 
> line_id is the number corresponding to the line you want to pull from the INI file (or cache, if already fetched before or precached)
> 
> default_value is the string to return if the book corresponding to the user's language doesn't exist
> 
> output is the string returned from the cache, INI file, or the default_value, depending on the result.

_If the requested line is found and isn't cached, it will be when this is run._

***

* babel.get_user_lang() -> string current_language

Retrieves the user's currently selected language preference

***

* babel.register_custom_lang(string folder_path, string language_code)

Adds a new language to Babel's configuration menu.
> folder_path should be formatted as explained in babel.register()
> 
> language_code should be formatted as explained in babel.register() as well

_This can be thought of as Babel's own function for adding new books to its own shelf. The books on its shelf determine what language a user can select in the Babel configuration menu._

***

Babel also supports the usual CCD1 API calls:
* babel.CCD1 = true, Standard CCD1 support flag
* babel.open() -> Opens Babel's configuration menu
* babel.config() -> Opens Babel's configuration menu
* babel.smart_config = {}, Standard CCD1 configuration system
* babel.description = "", Standard CCD1 description string
* babel.manifest = {}, Standard CCD1 file manifest
* babel.commands = {}, Standard CCD1 list of registered commands