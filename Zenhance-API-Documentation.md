## configuration

This is the current configuration object available as a property.

    //assuming Zenhance is already running
    var Z = require('zenhance');

    //display current configuration
    console.info(Z.configuration);

## controller( controllerName )

Retrieves the controller class specified by the controllerName argument.  Please note that all controllers must be stored under the /application/controllers directory or a subdirectory therein.  For an example of the model format see the [Controller Documentation](Controller-Documentation).

    var Z = require('zenhance');
    var indexController = Z.controller('IndexController');

The above example will load and retrieve the controller located at /application/controllers/IndexController.js.

## library( libraryName )

Retrieves the library resource specified by the libraryName.  Please note that all library resources must be stored under the /library directory or a subdirectory therein.  For an example of the model format see the [Library Documentation](Library-Documentation).

    var Z = require('zenhance');
    var utility = new Z.library('Tools/Utility');

The above example will load and retrieve the library resource located at /library/Tools/Utility.js.

## model( modelName )

Retrieves the model specified by the modelName argument.  Please note that all models must be stored under the /application/models directory or a subdirectory therein.  For an example of the model format see the [Model Documentation](Model-Documentation).

## run()

This sets up and executes the Zenhance server.

    require('zenhance').run();

## script( configuredPath, resourceName )

Retrieves the class or resource specified by the configuredPath and resourceName.  The .js extension will be added automatically to the resourceName attribute upon retrieval.

    var Z = require('zenhance');
    var someScript = Z.script(Z.configuration.paths.application, "someFile");

The above example is the equivalent of loading the script file located at /application/someFile.js, using this method should be avoided if possible.

