## configuration

This is the current configuration object available as a property.

    //assuming Zenhance is already running
    var Z = require('zenhance');

    //display current configuration
    console.info(Z.configuration);

| Parameter Name | Description | Default Value |
| -------------- | ----------- | ------------- |
| path.root      | The application root path. | / |
| path.application | The application path. | /application |
| path.library | The library path. | /library |
| path.configs | The configs path. | /application/configs |
| path.controllers | The controllers path. | /application/controllers |
| path.models | The models path. | /application/models |
| path.views | The views path. | /application/views |
| path.layouts | The layouts path. | /application/layouts |
| path.scripts | The view scripts path. | /application/views/scripts |
| path.public | The public path. | /public |
| encoding | The encoding type to use for reading/writing files. | "UTF-8" |
| server.port | The port to use for the application. | 3000 |
| server.static | An array of directories or files used to server static content. | ["/public", "/favicon.ico"] |
| template.engine | The extension and template engine to use for views. | "handlebars" |
| template.layout | The default layout name to use for rendering views. | null |
| error.reporting | Whether or not to report application errors to the client. | true |
| verbose.route | Show verbose routing messages. | false |
| verbose.cache | Show verbose caching messages. | false |

In the application.json file the following dynamic values can be used.

| Parameter Name | Parameter Value |
| -------------- | --------------- |
| ${root}        | Evaluates to the value of (path.dirname(require.main.filename)) |

## configuration.template.safeString

A user configurable function used by the template engine to return HTML content for partials and layouts.  The function receives a single html argument and must return the template specific object for rendering raw HTML content.  The following example is the default [Handlebars](http://handlebarsjs.com/) implementation.

    // /application/Bootstrap.js
    'use strict';

    var Z = require('zenhance');
    var Handlebars = require('handlebars');

    class Bootstrap {

        initSafeString(){
            Z.configuration.template.safeString = function(html){
                return new Handlebars.SafeString(html);
            }
        }

    }

In this way when the application starts the initSafeString() method will be invoked an assign a safeString method.  If you are using a template engine other than [Handlebars](http://handlebarsjs.com/) then you will need to implement your own working configuration.template.safeString method.

    

## controller( controllerName, moduleName )

Retrieves the controller class specified by the controllerName argument.  Please note that all controllers must be stored under the /application/controllers directory or a subdirectory therein.  For an example of the controller format see the [Controller Documentation](Controller-Documentation).  If the optional moduleName argument is specified, then the matching controller found at /application/modules/{module-name}/controllers/{ControllerName}.js will be used.

    var Z = require('zenhance');
    var indexController = Z.controller('IndexController');

The above example will load and retrieve the controller located at /application/controllers/IndexController.js.

    var Z = require('zenhance');
    var indexController = Z.controller('IndexController', 'rest');

The above example will load and retrieve the module controller located at /application/modules/rest/controllers/IndexController.js.    

## express.application

The [Express](http://expressjs.com/en/api.html) application property retrieves the currently configured [Express](http://expressjs.com/en/api.html) application instance.  This can be used for customization outside the bounds of what the Zenhance MVC provides.

## library( libraryName )

Retrieves the library resource specified by the libraryName.  Please note that all library resources must be stored under the /library directory or a subdirectory therein.  For an example of the model format see the [Library Documentation](Library-Documentation).

    var Z = require('zenhance');
    var utility = new Z.library('Tools/Utility');

The above example will load and retrieve the library resource located at /library/Tools/Utility.js.

## model( modelName )

Retrieves the model specified by the modelName argument.  Please note that all models must be stored under the /application/models directory or a subdirectory therein.  For an example of the model format see the [Model Documentation](Model-Documentation).

## registry

Retrieves the Zenhance registry object.  For more information see the [Registry documentation](Registry-Documentation).

## run()

This sets up and executes the Zenhance server.

    require('zenhance').run();

## script( configuredPath, resourceName )

Retrieves the class or resource specified by the configuredPath and resourceName.  The .js extension will be added automatically to the resourceName attribute upon retrieval.

    var Z = require('zenhance');
    var someScript = Z.script(Z.configuration.paths.application, "someFile");

The above example is the equivalent of loading the script file located at /application/someFile.js, using this method should be avoided if possible.

