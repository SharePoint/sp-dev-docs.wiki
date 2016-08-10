## Samples
**_You are free to skip directly to the samples, but the introduction will give you a high level overview and hopefully allow you to import libraries more easily._**

* [JQuery + JQueryUI (bundled)](https://github.com/OfficeDev/SharePointUXFramework/wiki/How-to-add-an-external-library-to-a-WebPart-or-App#npm-package)
    * [Not bundled](https://github.com/OfficeDev/SharePointUXFramework/wiki/How-to-add-an-external-library-to-a-WebPart-or-App#not-bundled)
* Local AMD module (HelloWorldModule.js)
    * [Bundled](https://github.com/OfficeDev/SharePointUXFramework/wiki/How-to-add-an-external-library-to-a-WebPart-or-App#amd-module)
    * [Not bundled](https://github.com/OfficeDev/SharePointUXFramework/wiki/How-to-add-an-external-library-to-a-WebPart-or-App#not-bundled-1)
* Non-AMD script (HelloWorld.js)
    * [Bundled](https://github.com/OfficeDev/SharePointUXFramework/wiki/How-to-add-an-external-library-to-a-WebPart-or-App#non-amd)
    * [Not bundled](https://github.com/OfficeDev/SharePointUXFramework/wiki/How-to-add-an-external-library-to-a-WebPart-or-App#not-bundled-2)
* ModuleLoader
    * [Loading JSOM](https://github.com/OfficeDev/SharePointUXFramework/wiki/How-to-add-an-external-library-to-a-WebPart-or-App#loading-jsom)
    * [Loading JQuery from a CDN](https://github.com/OfficeDev/SharePointUXFramework/wiki/How-to-add-an-external-library-to-a-WebPart-or-App#jquery)
    * [Loading JQuery & JQueryUI](https://github.com/OfficeDev/SharePointUXFramework/wiki/How-to-add-an-external-library-to-a-WebPart-or-App#jquery--jqueryui)
    * [Loading JQuery & a Non-AMD plugin](https://github.com/OfficeDev/SharePointUXFramework/wiki/How-to-add-an-external-library-to-a-WebPart-or-App#jquery--non-amd-plugin)

## Introductory Questions

There are some questions you should ask yourself before trying to load your dependency.

1. Is the library available as a NodeJS package?
1. If not, does the library released have an AMD header?
1. Do you want the library to be included in your WebPart's JS bundle, or deployed in a separate file?
1. Alternately, do you insist on loading the script from an external CDN (**not recommended**)?

## Overview, or, what does it mean to import a library?

### TypeScript

It is generally recommended that you install or create typings for all libraries you want to use. For modules, these typings should also have a `declare module "mymodule"` which allows you to `import mymodule from 'mymodule'`.

The `import` or `export` statements will cause TypeScript to compile your source into a module. Example:

```typescript
import foo from 'foo';       // ES6 import
import bar = require('bar'); // CommonJS import
export default foo(bar);
```

is compiled to:

```javascript
// AMD import
define(["require", "exports", 'foo', 'bar'], function (require, exports, foo_1, bar) {
    "use strict";
    Object.defineProperty(exports, "__esModule", { value: true });
    exports.default = foo_1.default(bar);
});
```

Another way to import things is to use the plain `require` statement. If you do this, you don't get any automatic typings. For example, the following TypeScript

```typescript
import foo from 'foo';     // ES6 import
var bar = require('bar');  // Not using import keyword
export default foo(bar);
```

is compiled to:

```javascript
// AMD import
define(["require", "exports", 'foo'], function (require, exports, foo_1) {
    "use strict";
    var bar = require('bar'); // Not using import keyword
    Object.defineProperty(exports, "__esModule", { value: true });
    exports.default = foo_1.default(bar);
});
```

Notice how TypeScript does not do anything when you use `require('contoso')` without `import`.

### WebPack

The purpose of the WebPack bundler is to combine several modules together into a single bundled JavaScript source. This is similar to Browserify, Smash, and other tools. The bundler will search all the compiled TypeScript output for various instances of AMD and CommonJS style require statements. This means that in the **both** examples above, **both** `foo` and `bar` would be detected.

WebPack uses the default Node resolution algorithm for determining where a file that you are trying to import is. This goes something like:
 * If it is a relative path (`require('../../jquery')) look for the file in that location
 * Otherwise, look in node_modules
 * If not there, look in the current directory
 * If not there, continue to look at parent directories until we reach the filesystem root

#### External dependencies

By default, WebPack will attempt to bundle **all** dependencies into your final bundle. This may not be desirable in all cases. For example, you may have several WebParts that use JQuery. You probably don't want JQuery to be bundled into each WebPart. Instead, you probably want to separate JQuery into another bundle. This can be done rather trivially.

Open `config/config.json` and add an entry to the `externals` map. The key would be the name of the the you would be importing, and the value is the path to the script. For example, if we added `'jquery': 'node_modules/jquery/dist/jquery.js'`, we would say anytime we `require('jquery')` or `import * as $ from 'jquery'`, we would load the script from node_modules.

Note that `externals` entries will override the normal Node module resolution algorithm outlined above.

All resources referenced in this manner will be hooked into the deployment system, and copied into the `deploy` dir.

### Module Loader
The Module Loader is a last-ditch option for loading scripts onto the page. If you use the module loader, you are pointing at an external script, likely hosted on a CDN or a SharePoint list. Using this option, you lose the benefits of hooking into the deployment system (such as having your dependencies get pre-loaded when the WebPart loads). Also, if the external script goes down, your WebPart may be broken.

At the current time, the ModuleLoader is the only acceptable way of loading the JSOM, as well as the only way of pointing at a script that is hosted externally. 

Nothing that is imported by the ModuleLoader is detected by WebPack.

## Examples


### NPM Package

Importing a package like JQuery from NPM could not be easier! Since JQuery is released as a module, it is also trivial to load various JQuery plugins that respect the AMD/UMD convention.

In this example, we will load JQuery & JQuery UI plugin into the WebPart.

* If you don't have the TSD tool installed already, install it like this:
    * `npm install -g tsd`

* In the console at the root of your project, run:
    * `npm install jquery jqueryui --save`
    * `tsd install jquery jqueryui --save`

* At the top of your WebPart, import both of these libraries. You will note that we simply `require` JQueryUI. This is because JQueryUI does not actually export anything, it simply augments JQuery.
    * `import * as $ from 'jquery'`;
    * `require('jqueryui')`

* CSS can be loaded simply by requiring the CSS file. There are still some issues with doing this with JQueryUI, as some image resource are not properly being bundled. A simple workaround for DevKitchen is to use the `ModuleLoader.loadStyle()` to load the CSS from a CDN. This will properly link to the icon resources.

* Anywhere in your code, you should be able to use `$('#mydialog').dialog();`

#### Not Bundled
By default, WebPack will include JQuery & JQuery UI in your WebPart bundle. If you don't want them to be included, but would rather them be deployed as separate files, simply update `config.json`, adding two entries to `externals`:

```javascript
{
  'jquery': 'node_modules\jquery\dist\jquery.js',
  'jqueryui': 'node_modules\jqueryui\jquery-ui.js'
}
```

### Local Script
#### AMD Module
For this example, assume we have a local script named `src/HelloWorld.js` with the following content:

```javascript
(function (root, factory) {
  if (typeof define === 'function' && define.amd) {
    // AMD
    define([], function () {
      return (root.returnExportsGlobal = factory());
    });
  } else {
    // Global Variables
    root.returnExportsGlobal = factory();
  }
}(this, function () {
  return function() {
    alert('Hello, World!');
  }
}));
```

You will likely also want to create typings for this.

##### Bundled

By default, this script will be bundled as long as it is referenced from your webpart source (again, using the node module resolution logic). For example, if this script was in `src/HelloWorld.js` and our WebPart `src/webPart/MyWebPart.js`, you could import it with:

```typescript
const HelloWorld: () => void = require('../HelloWorld')
```
or
```typescript
const HelloWorld: () => void = require('HelloWorld') // this works because HelloWorld is in a parent directory
```

##### Not Bundled
#### Non-AMD
For this example, assume we have a script named `src/HelloWorld.js`, with the following content:

```javascript
function HelloWorld() {
  alert('Hello, World!');
}
```

**Ideally**, you should bug the author to release their scripts in an AMD-compliant way, ensuring that it doesn't overwrite global variables and can be properly loaded on a page with multiple of the same WebPart.

Additionally, you will want to ensure that you have created proper typings for your script.

##### Bundled
Bundling a non-AMD script file is relatively easy.

* Ensure that the WebPack script loader is installed:
    * `npm install --save script-loader`

* Add the require statement in your WebPart.
    * Note that this path is resolved using the Node module resolution rules, and can be relative.
    * `require('script!../HelloWorld')`


##### Not Bundled
* At the top of your file, add:
```typescript
require('set-webpack-public-path!');
```

* Import the module loader:
    * `import ModuleLoader from '@ms/sp-module-loader';`


* Where you need to use the resource...
```javascript
ModuleLoader.loadScript(require('file!HelloWorld'), 'HelloWorld').then((h) => {
  h();
});
```
* Ensure that the path to the script is set, and that you are extracting the global variable.

### CDN
#### Recommended way
**Sorry, this is currently broken!**

#### Using ModuleLoader
In the worst case you can always load scripts from the module loader. The downside of this would be hard-coding a URL into your WebPart.

**IMPORTANT!** If you encounter an error about combokeys, please run `tsd install combokeys --save`!

The ModuleLoader has two variations of the function.

`ModuleLoader.loadScript(script)` - which loads a script onto the page, assuming it is an AMD module, and returning the export from the module. See the JQuery example.

`ModuleLoader.loadScript(script, globalVariableName)` - which loads a script onto the page as a global, allowing the script to overwrite variables on the global namespace (bad!). The value of `globalVariableName` is returned as a Promise. See the JSOM example.

Additionally, the ModuleLoader comes with other functions for loading CSS onto the page.

#### JQuery
Here is an example that loads JQuery:

* Import the module loader:
    * `import ModuleLoader from '@ms/sp-module-loader';`
	
* Anywhere in your code, just add:
```typescript
ModuleLoader.loadScript('http:/code.jquery.com/jquery-3.1.0.js').then(($: JQueryStatic) => {
  /* Do something with $ */
});
```

#### JQuery & Non-AMD Plugin
Here is an example that loads JQuery and JQuery weather. The weather plugin assumes that jQuery is loaded onto the global window object. **In this case, we would use the second parameter to pass the global variable around.**

* Import the module loader:
    * `import ModuleLoader from '@ms/sp-module-loader';`
	
* Anywhere in your code, just add:
```typescript
ModuleLoader.loadScript('https://code.jquery.com/jquery-2.1.1.min.js', 'jQuery').then(($: JQueryStatic) => {
  ModuleLoader.loadScript('https://cdnjs.cloudflare.com/ajax/libs/jquery.simpleWeather/3.1.0/jquery.simpleWeather.min.js', 'jQuery').then(() => {
    $( '#learnmore' ).on( 'click', ( event: JQueryEventObject ) => {
      ($ as any).simpleWeather({
        location: 'Austin, TX',
        woeid: '',
        unit: 'f',
        success: (weather) => {
          this.domElement.innerHTML = '<p>'+weather.temp+'&deg;'+weather.units.temp+'</p>';
        },
        error: (error) => {
          this.domElement.innerHTML = '<p>'+error+'</p>';
        }
      });
    });
  });
});
```

#### JQuery + JQueryUI
Here is an example that loads JQuery and JQuery UI. Both are AMD modules so they are loaded seamlessly.

* Import the module loader:
    * `import ModuleLoader from '@ms/sp-module-loader';`
	
* Anywhere in your code, just add:
```typescript
ModuleLoader.loadScript('http:/code.jquery.com/jquery-3.1.0.js').then(($: JQueryStatic) => {
  ModuleLoader.loadScript('https://code.jquery.com/ui/1.12.0/jquery-ui.js').then(() => {
    $('#dialog').dialog();
  });
});
```


#### Loading JSOM
* In the project root, run the following command:
    * `tsd install sharepoint`

* In your WebPart source code, add the following import:
    * `import ModuleLoader from '@ms/sp-module-loader';`

* In the Render() method, add the following code:
```typescript```
ModuleLoader.loadScript('/_layouts/15/init.js', '$_global_init').then(() => {
    ModuleLoader.loadScript('/_layouts/15/MicrosoftAjax.js', 'Sys').then(() => {
        ModuleLoader.loadScript('/_layouts/15/SP.Runtime.js', 'SP').then(() => {
            ModuleLoader.loadScript('/_layouts/15/SP.js', 'SP').then(() => {
                /* Do something with the JSOM! */
            });
        });
    });
});
```