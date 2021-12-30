# ✈️ Jump to section
- [menup.config](#menupconfg)
- [menup.drawer](#menupdrawer)
- [menup.include](#menupinclude)
- [menup.markdown](#menupmarkdown)
- [menup.plugins](#menupplugins)
- [menup.store](#menupstore)
- [menup.von](#menupvon)  
## ⚠️ Danger zone [(don't use these)](#-stuff-you-shouldnt-use)
- [menup.control](#menupcontrol)
- [menup.db](#menupdb)
- [menup.options](#menupoptions)

# ✅ Stuff you should use
The following are API's implemented by MPR for use by plugins.
## menup.confg
Simple Key:Value store. Keys defined within the manifest's config can have their value easily changed by the user.

### `menup.config.get(id, key, default)`
- id: Plugin ID containing the config value
- key: Key of the option
- default: Optional default to return should the result be nil  
_**Returns** value, default, or nil._

### `menup.config.set(id, key, value)`
- id: Plugin ID to set the config value
- key: Key of the option (Doesn't have to be declared in manifest)
- value: Value of the option

## menup.drawer
A generic pop-up menu containing some buttons, intended to provide easier access to plugin functions/GUI's.  

### `menup.drawer.add(id, text, callback, icon)`
- id: Key of the entry. This is used to sort the list alphabetically
- text: Text displayed on the button
- callback: Function called when button is clicked
- icon: Optional material path to an icon  
Note: This is (currently) not automatically removed when your plugin is disabled.  
Consider using [menup.drawer.del](#menupdrawerdelid) within your plugin's [unload function](https://github.com/djsime1/menu-plugins-redux/wiki/Developing-a-plugin#%EF%B8%8F-unload-function).

### `menup.drawer.buttons`
The table used to generate the pop-up menu in [menup.drawer.open](#menupdraweropenx-y).  
Keys are the ID (from [menup.drawer.add](#menupdraweraddid-text-callback-icon)) and values are a table containing `{text, callback, icon}`.

### `menup.drawer.del(id)`
- id: Key of the entry to remove

### `menup.drawer.open(x, y)`
Opens a DermaMenu containing items [created above](#menupdraweraddid-text-callback-icon). There will always be a "Manage plugins" button at the bottom.  
X & Y coordinates are optional. Without them, it will open on the mouse cursor.

## menup.include
You should use this when including another file from the plugin directory.

### `menup.include(path)`
- path: File name/path, based from garrysmod/lua/menu_plugins  
Same as `include("menu_plugins/" .. path)`, but you should use this instead.  
_**Returns**  whatever the include call would._

## menup.markdown
Render markdown to HTML using the bundled [markdown.lua library](https://github.com/mpeterv/markdown).

### `menup.markdown(md)`
- md: The markdown document to format into HTML  
_**Returns** raw HTML._

## menup.store
A string that should be used to store non-Key:Value data. This should be used instead of writing to a file when appropriate.  
I'm not your dad, but **I advise against writing large amounts of data here**, since it's stored in a SQLite database.

### `menup.store.get(id, default)`
- id: Plugin ID to get the datastore string from
- default: Value to return should the store be false-ey  
_**Returns** store, default, or nil._

### `menup.store.set(id, str)`
- id: Plugin ID to set the datastore string
- str: The actual string to store

## menup.plugins
A table containing all loaded plugins, their manifest, and then some. You should use this to get info about other plugins.  
**Note:** Legacy plugin ID's are `legacy.filename` without the file's extension.  
_**You SHOULD NOT modify anything in this table.**_ Instead, use the [menup.control](#menupcontrol) functions.  
Key is the ID of the plugin, value is a table containing the following _in addition to [the manifest laid out here](https://github.com/djsime1/menu-plugins-redux/wiki/Developing-a-plugin#-manifest)_:
- `enabled`: Boolean, whether or not the plugin is currently enabled.
- `file`: Name of the file it was loaded from
- `func`: The function that loads the plugin, don't call this directly!
- `legacy`: Boolean, true if the plugin is legacy/doesn't have a manifest
- `undo`: The unload function, don't call this directly!

## menup.von
Sterilize & De-sterilize tables using the bundled [vON library](https://github.com/vercas/vON). This is an alternative to using util.JSON functions.  
The data types that can be sterilized can be found by [reading here](https://github.com/vercas/vON/blob/master/von.lua#L38:L56).

### `menup.von.deserialize(str)`
- str: The previously sterilized string.  
_**Returns** de-sterilized table._

### `menup.von.serialize(table)`
- table: A table to sterilize into a string.  
_**Returns** sterilized string._

# ❌ Stuff you shouldn't use
The following are functions you shouldn't use, either because they are for internal use or may change in the future.  
These are documented for the sake of clarity.

## menup.control
Functions for managing plugins

### `menup.control.disable(id, save)`
- id: Plugin ID to disable
- save: Whether or not this should apply for future game restarts; Default true  
_**Returns** true if successful (no errors), else false (pcall)_

### `menup.control.enable(id, save)`
- id: Plugin ID to enable
- save: Whether or not this should apply for future game restarts; Default true  
_**Returns** true if successful (no errors), else false (pcall)_

### `menup.control.load(source, name)`
- source: Either a file path, or a function
- name: Necessary when source is a function  
This loads & registers a plugin, but does not run it.  
_**Returns** extended manifest, [same format as under menup.plugins table; read above](#menupplugins)._

### `menup.control.preload(function)`
- function: A function containing the compiled plugin  
This extracts the extended manifest without running or registering the plugin in MPR.  
_**Returns** extended manifest, [same format as under menup.plugins table; read above](#menupplugins)._

### `menup.control.run(id)`
- id: ID of the plugin to run  
You should take a look at [menup.control.enable](#menupcontrolenableid-save) instead of this.  
_**Returns** true if successful (no errors), else false (pcall)_

### `menup.control.shouldload(id, enabled)`
- id: ID of the plugin to set the default state
- enabled: true/false, dictates if the plugin should run on game open

### `menup.control.undo(id)`
- id: ID of the plugin to run the unload function for.  
You should take a look at [menup.control.disable](#menupcontroldisableid-save) instead of this.  
_**Returns** true if successful (no errors), else false (pcall)_

## menup.db
Functions for interfacing with the database table used by MPR. Specifically, the menup_redux table within the mn.db file.  
_**You should really use [menup.config](#menupconfig)/[store](#menupstore) instead of these!**_

### `menup.db.del(key)`
- key: Key to delete from the database

### `menup.db.get(key, default)`
- key: Key to get from the database
- default: Value to return should there be no value stored  
_**Returns** value, default, or nil. (Always returns nil if key was deleted less than a second ago)_

### `menup.db.list(query)`
- key: SQL Match string, checked with the LIKE keyword  
_**Returns** matching results_

### `menup.db.set(key, value)`
- key: Key to set the value of
- value: Value to store in the key

## menup.options
Here to make legacy plugins work, _**you should use [menup.config](#menupconfig) instead of this.**_ All ID's are automatically prefixed with `legacy.`

### `menup.options.addOption(id, key, default)`
Same as menup.options.setOption if key doesn't exist.

### `menup.options.getOption(id, key, default)`
Same as menup.config.get, but the ID is prefixed with `legacy.`

### `menup.options.getTable()`
ONLY returns configs of legacy plugins.

### `menup.options.setOption(id, key, value)`
Same as menup.config.set, but the ID is prefixed with `legacy.`