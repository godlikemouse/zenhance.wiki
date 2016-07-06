## model( modelName )

Retrieves the model specified by the modelName argument.  Please note that all models must be stored under the /application/models directory or a subdirectory and must adhere to the NodeJS module format.  For an example of the model format see the [Model Documentation](Model-Documentation).

## run()

This sets up and executes the Zenhance server.

    var Z = require('zenhance');
    Z.run();