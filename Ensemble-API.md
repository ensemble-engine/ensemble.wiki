**_A reference list of all public functions available from the `ensemble.js` library_**

This page is under construction. Stay tuned for full function definitions! In the meantime refer to the comments above function definitions in the standalone `ensemble.js`. 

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
document.addEventListener('ensembleLoaded', init); 
// where `init()` is a function you've defined elsewhere
```

The custom event, `ensembleLoaded`, is triggered at the end of `ensemble.js`, when `ensemble` is fully loaded. If you don't put all your `ensemble` function calls in a callback like this, your page will sometimes load correctly and sometimes won't, throwing `Uncaught ReferenceError: ensemble is not defined`. You can alternatively use Window's built-in `load` event instead of `ensembleLoaded`:

```js
window.addEventListener('load', init);
``` 

In the event listener you should call `ensemble.loadFile()`, and the appropriate other load functions for your schema, trigger rules, volition rules, characters, history, and actions, _before_ calling any other `ensemble` functions that depend on them. 

### `ensemble.loadFile(filename)`

Loads a JSON file using an XMLHttpRequest, parses the JSON string into a JavaScript object, and returns that object. Does not do anything particularly Ensemble-specific.  

If you're defining your social domain in separate files (`schema.json`, `actions.json`, etc), call `loadFile()` for each file. A full domain requires schema, actions, characters, history, volition rules, and trigger rules. You can name the files whatever you want as long as you keep track of the parsed output of `loadFile()` for each of those definitions, in order to pass them to the correct loading function (`loadSocialStructure(parsedSchemaJSON)`, `addActions(parsedActionsJSON)`, etc).

Alternatively, you could store your definitions as JSON objects directly in your JavaScript, in which case you wouldn't need to call `loadFile()`. This may be preferable for deploying a game or other project that uses Ensemble, so you aren't making unnecessary HttpRequests. The authoring tool will not accept this as input however; it expects domain definition objects to exist in their own JSON files. 

**Parameters:** filename - a String of the relative path to the data file  
**Returns:** A JSON object containing the parsed contents of the given file  
**Example:** 
```js
var rawSchema = ensemble.loadFile("data/schema.json")
```  
Assuming that, relative to the file this function is being called from, there is a `data` directory with the file `schema.json`, the schema will be loaded into Ensemble, and `rawSchema` will have the contents of the JSON file.

### `ensemble.loadSocialStructure(data)`

Validates a given JSON string or object schema definition and restructures it slightly for internal ensemble.js use. This should be called before loading in any other aspects of Ensemble (history, rules, actions, etc), since their loading functions reference the internal data model created by `loadSocialStructure()`.

**Parameters:** data - the JSON object to load, containing a schema definition. Typically the result of a call to `loadFile()`.    
**Returns:** A slightly restructured (and more redundant) schema definition object for faster internal `ensemble.js` lookup. Authors shouldn't ever need to use this representation directly.   
**Example:** 
```js
var rawSchema = ensemble.loadFile("data/schema.json");
ensemble.loadSocialStructure(rawSchema);
```

### `ensemble.addActions(data)`

Takes a JSON string or object definition of one or more actions and stores it in the currently active action library. This effect is cumulative; calling this function on multiple objects will lead to the actions from both objects being stored in the action library.

**Parameters:** data - the JSON object to load, containing a definition of one or more actions. Typically the result of a call to loadFile().    
**Returns:** An array of every action currently stored in the action library   
**Example:** 
```js
var rawActions = ensemble.loadFile("data/actions.json"); 
ensemble.addActions(rawActions);
```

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

