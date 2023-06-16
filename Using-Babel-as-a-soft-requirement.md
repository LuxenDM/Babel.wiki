Babel doesn't need to be a hard requirement to use in your mod. A good example of this would be the Hitmarker GUI configuration system available on NexusMods; by using a dummy function to simply pass back the "default" string when Babel isn't present, and then overwriting that function with a proper wrapper to babel.fetch(), it is capable of optionally supporting Babel with minimal effort.

First, create a "dummy" function and some variables for Babel and to store a shelf key later:

`local babel, shelf`

`local function bstr(id, val)
    return val
end`

Anywhere in your code that you wish to pass a string, note the ID down in your base language file and pass your string like normal. For instance, 

`bstr(4, "Yarr, its speak like a pirate day!")`

Then, create a function to run once Babel has been initialized, and have it
1. Obtain the Babel class table from the LME (please don't use execute() for each and every babel call! That's horridly inefficient!)
2. Register for a shelf and resolve your supported languages
3. Overwrite your dummy function with a proper handler
4. Optionally, create a function for allowing external mods to add more books to your shelf somehow

For example, here's the function as provided by the hitmarker config plugin:

`local function babel_func()`

`	if lib.is_ready("babel", "0") then`

`		babel = lib.get_class("babel", "0")`

`		ref_key = babel.register('plugins/hmconfig/', {'en', 'es', 'fr', 'pt'})`

`		bstr = function(id, def_val)`

`			return babel.fetch(ref_key, id, def_val)`

`		end`

`	end`

`end`


Finally, create Babel as a soft dependency using the require() function from your LME:

`lib.require({{name='babel', version='1.0.0'}}, babel_func)`

When Babel is activated by your LME, your function will be run immediately, and any calls to our bstr() function will be appropriately handled; if Babel exists before your code, your function will run right away, too.