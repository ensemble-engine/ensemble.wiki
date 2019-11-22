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

The custom event, `ensembleLoaded`, is triggered at the end of `ensemble.js`, when `ensemble` is fully loaded. If you don't put all your `ensemble` function calls in a callback like this, your page will sometimes load correctly and sometimes won't, throwing `Uncaught ReferenceError: ensemble is not defined`. 

In the event listener you should call `ensemble.loadFile()`, and the appropriate other load functions for your schema, trigger rules, volition rules, characters, history, and actions, _before_ calling any other `ensemble` functions that depend on them. 

### `ensemble.loadFile(filename)`

Loads a JSON file using an XMLHttpRequest, parses the JSON string into a JavaScript object, and returns that object. Does not do anything particularly Ensemble-specific.  

If you're defining your social domain in separate files (`schema.json`, `actions.json`, etc), call `loadFile()` for each file. A full domain requires schema, actions, characters, history, volition rules, and trigger rules. You can name the files whatever you want as long as you keep track of the parsed output of `loadFile()` for each of those definitions, in order to pass them to the correct loading function (`loadSocialStructure(parsedSchemaJSON)`, `addActions(parsedActionsJSON)`, etc).

Alternatively, you could store your definitions as JSON objects directly in your JavaScript, in which case you wouldn't need to call `loadFile()`. This may be preferable for deploying a game or other project that uses Ensemble, so you aren't making unnecessary HttpRequests. The authoring tool will not accept this as input however; it expects domain definition objects to exist in their own JSON files. 

**Parameters:** `filename` - a string of the relative path to the data file  
**Returns:** A JSON object containing the parsed contents of the given file  
**Example:** 
```js
var rawSchema = ensemble.loadFile("data/schema.json")
```  
Assuming that, relative to the file this function is being called from, there is a `data` directory with the file `schema.json`, the schema will be loaded into Ensemble, and `rawSchema` will have the contents of the JSON file.

[TODO: For each of the below loading functions, add a link to the appropriate JSON definition documentation]

### `ensemble.loadSocialStructure(data)`

Validates a given JSON string or object schema definition and restructures it slightly for internal ensemble.js use. This should be called before loading in any other aspects of Ensemble (history, rules, actions, etc), since their loading functions reference the internal data model created by `loadSocialStructure()`. Not cumulative. 

**Parameters:** `data` - a [schema definition](../Schema) JSON object to load. Typically the result of a call to `loadFile()`.    
**Returns:** A slightly restructured (and more redundant) schema definition object for faster internal `ensemble.js` lookup. Authors generally don't need to use this return value. Use `getSocialStructure()` instead.   
**Example:** 
```js
var rawSchema = ensemble.loadFile("data/schema.json");
ensemble.loadSocialStructure(rawSchema);
```

### `ensemble.addCharacters(data)`

Takes a JSON string or object definition of characters and stores it for internal Ensemble use. Not cumulative. Doesn't do any validation (yet). 

**Parameters:** `data` - a cast definition JSON object to load. Typically the result of a call to `loadFile()`. It should contain a top-level key, `cast`, whose value is a dictionary whose keys are character identifiers and whose values are objects with character metadata (such as the key, `name`).   
**Returns:** An array of character ID strings. Can store this or use `getCharacters()`.     
**Example:** 
```js
var rawCast = ensemble.loadFile("data/cast.json"); 
ensemble.addCharacters(rawCast);
```

### `ensemble.addRules(data)`

Takes a JSON string or object definition of either volition rules or trigger rules, validates it, and stores it for internal Ensemble use. You should expect to call this function at least twice: for volition rules and for trigger rules. This function is cumulative; calling it on multiple objects of the same type will lead to the rules from both objects being stored in the appropriate rules library.

**Parameters:** `data` - a volition rules or trigger rules definition JSON object to load. Typically the result of a call to `loadFile()`. It should define top level keys `fileName`, `type`, and `rules`, where `type` is either `"volition"` or `"trigger"`.   
**Returns:** An array of unique ID strings for each rule added, in the form `type_num` (i.e. `["triggerRules_1", ..]`) Authors generally don't need to use this return value. Use `getRules(type)` instead.     
**Example:** 
```js
var rawTriggerRules = ensemble.loadFile("data/triggerRules.json");
ensemble.addRules(rawTriggerRules);

var rawVolitionRules = ensemble.loadFile("data/volitionRules.json"); 
ensemble.addRules(rawVolitionRules);
```

### `ensemble.addActions(data)`

Takes a JSON string or object definition of one or more valid actions and stores it in the currently active action library. This effect is cumulative; calling this function on multiple objects will lead to the actions from both objects being stored in the action library. There is currently no real validation of the actions at this step, though there should be (see issue [#79](https://github.com/ensemble-engine/ensemble/issues/79)).

**Parameters:** `data` - an actions definition JSON object to load. Typically the result of a call to `loadFile()`.    
**Returns:** An array of every action currently stored in the action library. Authors generally don't need to use this return value. Use `getAllActions()` instead.  
**Example:** 
```js
var rawActions = ensemble.loadFile("data/actions.json"); 
ensemble.addActions(rawActions);
```

### `ensemble.addHistory(data)`

Takes a JSON string or object definition of history data, validates it, and uses it to initialize the social record. This function is cumulative; calling it on multiple history objects will lead to the predicates from both objects getting stored to the social record. If there are duplicate statements (the same schema type, for the same character(s), for the same timestep, but different values), the second history object will overwrite the value given by the first.

**Parameters:** `data` - a history definition JSON object to load. Typically the result of a call to `loadFile()`. It should contain a top-level key, `history`, whose value is an array of timestep objects.   
**Returns:** A JSON object of the history that was just loaded in. Authors generally don't need to use this return value. Use `dumpSocialRecord()`, `getSocialRecordCopyAtTimestep(timestep)`, or `getSocialRecordCopy()` instead.  
**Example:** 
```js
var rawHistory = ensemble.loadFile("data/history.json"); 
ensemble.addHistory(rawHistory);
```

---

# Running

### `ensemble.calculateVolition(cast)`

Calculates the volitions of each character in the given cast at the current timestep. Each character in the cast will form volitions for every character, including themselves, for each intent.

Note: Might be renamed to `calculateVolitions()`, plural. See issue [#83](https://github.com/ensemble-engine/ensemble/issues/83). 

**Parameters:** `cast` - an array of character ID strings, the cast of characters to calculate volition for and between  
**Returns:** A calculated volition custom iterator object with functions `getFirst()`, `getNext()`, `getWeight()`, `dump()`, and `isAccepted()`. This object is passed to `getActions()` to calculate the actions characters want to perform given their volition scores. Call the `dump()` function of the returned calculated volition object for a dictionary containing the cast and their volitions in the form: 
```js
{
  "Simon": {
    "Monica": [
      { "category": "network", "type": "buddy", "intentType": true, "weight": 20 },
      { "category": "relationship", "type": "involved with", "intentType": true, "weight": 19 }
    ]
  },
  "Monica": {
    "Simon": [
      { "category": "network", "type": "romance", "intentType": false, "weight": 12 }
    ]
  }
}
```
Meaning Simon has 20 volition to increase their `buddy`-ness with Monica, and 19 volition to set their `involved with` relationship type to true, while Monica has 12 volition to _decrease_ their `romance` network with Simon. This is assuming the schema category `network` is scalar and `relationship` is boolean.
   
**Example:** 
```js
var cast = ensemble.getCharacters();
var calculatedVolitions = ensemble.calculateVolition(cast); 
console.log("Calculated volitions:", calculatedVolitions.dump());
```

### `ensemble.getActions(initiator, responder, calculatedVolitions, cast, numIntents, numActionsPerIntent, numActionsPerGroup)`

### `ensemble.doAction(actionName, initiator, responder, calculatedVolitions)`

### `ensemble.runTriggerRules(cast)`

Apply rules that conditionally change social state

### `ensemble.set(setPredicate)`

Set a particular social fact in the social record

### `ensemble.get(getPredicate)`

Get a particular social state value

### `ensemble.setupNextTimeStep(timestep)`

Progress timestep

### `ensemble.dumpSocialRecord()`

Print all history to the console

---

[Under construction]


