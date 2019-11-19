**_A reference list of all public functions available from the `ensemble.js` library_**

This page is under construction. Stay tuned for full function definitions!

# Loading and Initializing

### `ensemble`
This class is the top level interface into ensemble. Include the `ensemble.js` library file in your project to gain access to the global `ensemble` singleton object, which is used to call all Ensemble methods.

To ensure `ensemble` is fully loaded before you try to call its functions, add the following event listener to your Javascript code:

```js
document.addEventListener('ensembleLoaded', function (e){
  // Code to run when ensemble has finished loading
});
```

or 

```js
document.addEventListener('ensembleLoaded', init); // where `init()` is a function you've defined elsewhere
```

The custom event, `ensembleLoaded`, is triggered at the end of `ensemble.js`, when `ensemble` is fully loaded. If you don't put all your `ensemble` function calls in a callback like this, your page will sometimes load correctly and sometimes won't, throwing `Uncaught ReferenceError: ensemble is not defined`. You can alternatively use Window's built-in `load` event instead of `ensembleLoaded`:

```js
window.addEventListener('load', init);
``` 

In the event listener you should call `ensemble.init()`, `ensemble.loadFile()`, and the appropriate other load functions for your schema, trigger rules, volition rules, characters, history, and actions, _before_ calling any other `ensemble` functions that depend on them. 

### `ensemble.init()`

Initializes Ensemble (by initializing the current time step). This should be the first thing called after Ensemble has loaded and before any other `ensemble` function calls.

**Parameters:** None  
**Returns:** A String success message, "Ok", upon initialization  
**Example:** `var loadResult = ensemble.init(); // loadResult should be "Ok"`

### `ensemble.loadFile(filename)`

Loads a JSON file containing one of the following aspects of your social world: volition rules, trigger rules, characters, schema, actions, and history. This function needs to be called once for each file. It returns a JSON object representing the parsed contents of the file referenced via the passed in filename.

**Parameters:** filename - a String of the relative path to the data file  
**Returns:** A JSON object containing the parsed contents of the given file  
**Example:** 
```js
var rawSchema = ensemble.loadFile("data/schema.json")
```  
Assuming that, relative to the file this function is being called from, there is a `data` directory with the file `schema.json`, the schema will be loaded into Ensemble, and `rawSchema` will have the contents of the JSON file.

_TODO: Edit to make the difference between subsequent load and add functions more clear._

### `ensemble.loadSocialStructure(data)`

Takes a JSON object specifying a schema, and generates a set of factories with interfaces into that specification, allowing other aspects of Ensemble (history, rules, actions, etc) to reference them. This should be called before loading in any other aspects of ensemble (history, rules, actions, etc).

**Parameters:** data - the JSON object to load, containing the social world's schema    
**Returns:** An object with a property for each category name specified in the data file  
**Example:** 
```js
var rawSchema = ensemble.loadFile("data/schema.json");
var schema = ensemble.loadSocialStructure(rawSchema);
```

### `ensemble.addActions(data)`

[Under construction]

---

# Running

[Under construction]

- **calculateVolitions** - see what volitions a character has
- **getActions** - see what actions a character wants to do
- **set** - change social state
- **get** - get social state
- **runTriggerRules** - apply rules that conditionally change social state
- **dumpSocialRecord** - print all history to the console
- **setNextTimeStep** - progress timestep

