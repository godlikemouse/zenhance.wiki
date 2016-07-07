## configuration

This is the current configuration object available as a property.

    //assuming Zenhance is already running
    var Z = require('zenhance');

    //display current configuration
    console.info(Z.configuration);

## controller( controllerName )

Retrieves the controller class specified by the controllerName argument.

    var Z = require('zenhance');
    var indexController = Z.controller('IndexController');

## library( libraryName )

Retrieves the library resource specified by the libraryName.

    var Z = require('zenhance');
    var utility = new Z.library('Tools/Utility');

## model( modelName )

Retrieves the model specified by the modelName argument.  Please note that all models must be stored under the /application/models directory or a subdirectory and must adhere to the NodeJS module format.  For an example of the model format see the [Model Documentation](Model-Documentation).

## run()

This sets up and executes the Zenhance server.

    require('zenhance').run();

## script( configuredPath, resourceName )

Retrieves the class or resource specified by the configuredPath and resourceName.  The .js extension will be added automatically to the resourceName attribute upon retrieval.

    var Z = require('zenhance');
    var someScript = Z.script(Z.configuration.paths.application, "someFile");

The above example is the equivalent of loading the script file located at /application/someFile.js, using this method should be avoided if possible.

