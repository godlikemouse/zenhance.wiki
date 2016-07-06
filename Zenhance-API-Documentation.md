## model( modelName )

Retrieves the model specified by the modelName argument.  Please note that all models must be stored under the /application/models directory or a subdirectory and must adhere to the NodeJS module format.  For an example of the model format see the [Model Documentation](Model-Documentation).

## run()

This sets up and executes the Zenhance server.

    var Z = require('zenhance');
    Z.run();

## configuration

This is the current configuration object available as a property.

    //assuming Zenhance is already running
    var Z = require('zenhance');

    //display current configuration
    console.info(Z.configuration);