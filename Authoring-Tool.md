**_This page contains some pointers and useful info to know when using the Ensemble Authoring Tool._**

The authoring tool is a macOS and Windows desktop application that allows you to view and edit social domains, and interact with them through a console equipped with ensemble.js library functions. There is unfortunately no support for other operating systems at this time. (If you would like to contribute by compiling the Javascript to Linux, that would be awesome!) 

### Have a text editor open too
The tool currently supports volition rule, trigger rule, and schema editing and running, but does not yet support action, history, or character editing. You need to edit the raw JSON files for that. 

That's why, when using the tool, we recommend also having your favorite text editor open to your data files. 

### The tool autosaves every change to file
If you don't want to destructively change your domain while using the tool, consider making manual copies beforehand or using a version control system. 

### Refresh before re-loading
Hit one of the refresh buttons (⟳) at the top of the tool before you reload a set of data files. Otherwise, the tool will try to import objects from the new data into the currently loaded one. (There is an issue open to fix this behavior—[#77](https://github.com/ensemble-engine/ensemble/issues/77)). 