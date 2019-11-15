**_Information for people interested in developing the Ensemble Authoring Tool, the desktop app used for prototyping and developing new Ensemble domains._**

The Ensemble Authoring Tool source is Javascript that is compiled to native macOS and Windows code (and packaged with Node.js and Google’s Chromium browser engine) via [NW.js](http://docs.nwjs.io/en/latest/For%20Users/Getting%20Started/) to form native desktop apps that can, for example, read and edit files on a user's filesystem—this is the main reason the Ensemble Tool isn't just a web app. We use [Grunt](https://gruntjs.com/getting-started), a Javascript task runner, to automate the build process.

Browse the [open tool issues](https://github.com/ensemble-engine/ensemble/labels/ensemble%20tool) to find something to work on here. 

The relevant source files are in the [`ensembletool`](https://github.com/ensemble-engine/ensemble/tree/master/ensembletool) subdirectory.

## Testing

After making changes to `ensembletool` code, you can test some functionality by running an HTTP server and navigating to `localhost:YOURPORT/ensembletool/ensembleconsole.html` in your browser. 

For example, if you ran the following command to start a server at the root of the repository:

```
python -m SimpleHTTPServer 8080
```
...then you could navigate to `localhost:8080/ensembletool/ensembleconsole.html` to interact with the tool. 

You won't be able to load any new data files, because of file I/O security measures in browsers. You'll have to build the standalone desktop application to test with file I/O enabled. 

The test console does load a default domain though. The files used are specified in the `requirejs()` call in `ensembleconsole.js`:

```
"text!../data/socialData.json", "text!../data/ensemble-test-chars.json", "text!../data/testState.json", "text!../data/testTriggerRules.json", "text!../data/testVolitionRules.json", "text!../data/consoleDefaultActions.json"
```
...which you could replace with your own test data files if you wish. 

---

## Building the Authoring Tool from Source 

As mentioned above, we use Grunt and NW.js to build the tool. Although you should be able to build for macOs, Windows, and Linux systems all at once using the same pipeline, the current Grunt task does not successfully build for Windows (and we haven't tried Linux to my knowledge--see issue [#81](https://github.com/ensemble-engine/ensemble/issues/81)). So there are separate instructions for building a macOS app and a Windows exe.

If you're interested in modifying the build process, read the Getting Started pages of [Grunt](https://gruntjs.com/getting-started) and [NW.js](http://docs.nwjs.io/en/latest/For%20Users/Getting%20Started/) and the Ensemble Tool's [`Gruntfile.js`](https://github.com/ensemble-engine/ensemble/blob/master/Gruntfile.js). Be sure to update this document if any instructions change.

--- 

### Building a macOS version

Building the Ensemble Authoring Tool requires Node.js, NPM, and Grunt. You also need the Java Development Kit (JDK) to generate documentation via jsdoc, but that isn't strictly necessary.

#### 1. Install Node.js (first time machine setup only)

Note, NPM is installed when you install Node.js. Test if you already have them with: `node -v` and `npm -v` on a command line.
	
If not, download and use the installer programs (or package manager alternatives) on the [Node.js website](https://nodejs.org/en/download/).

You may also want to ensure your NPM is up-to-date with `npm update -g npm` (some systems may require `sudo`).

#### 2. Install Grunt (first time machine and new directory setup only)

_See also: the [Grunt Getting Started page](https://gruntjs.com/getting-started)_

If you're using Grunt for the first time on this machine, open a command shell and install the Grunt command line interface (CLI) by running: 

	npm install -g grunt-cli

You might have to preface this with `sudo` (on OSX, \*nix, BSD, etc) or run your command shell as Administrator (for Windows).

This will install the Grunt CLI globally, putting the grunt command in your system path, allowing it to be run from any directory, as long as you also have a local grunt install in that directory. 

Now, if you aren't already there, move to the top level `ensemble` directory (where the js, jslib etc. folders live), and install Grunt locally by running:

	npm install grunt

This should create a `node_modules` folder in this directory. You'll need to do this for every new directory that uses Grunt (e.g., if you re-clone Ensemble).

Then, install the project dependencies listed in `package.json` with:

	npm install

See a list of your newly installed packages with `npm list --depth=0`.  

#### 3. Build

And finally, run the following to build a macOS version of the authoring tool! 

	grunt build

This will generate a directory called `build` with executable 32 and 64-bit macOS app files. 

You'll be able run `grunt build` from now on in this directory, without having to repeat any of the above steps.

---

### Building a Windows version

The Grunt script doesn't seem to build a Windows version successfully. Instead, build Windows versions of the tool using the Python 3 script, `build-console-for-windows.py`. This can be done on either macOS or Windows. 

You'll need Python 3 installed. (Check with `python -V` on a command shell.) 

In the top-level `ensemble` directory, run:

	python build-console-for-windows.py

This should generate the `authoringTool-Windows` directory and a compressed version, `authoringTool-Windows.zip`. They contain a Windows executable of the authoring tool. 