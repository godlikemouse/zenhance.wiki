The Registry object is a centralized location for storing global information.  The Registry is accessible by using the Zenhance API.

    var Z = require('zenhance');
    console.info(Z.registry);

## get( key )

Retrieves the value for a given key.

    var Z = require('zenhance');
    console.info(Z.registry.get('foo'));

## set( key, value )

Sets the value for a given key

    var Z = require('zenhance');
    Z.registry.set('foo', 'bar');

## helpers

The helpers object which gets introduced into the controller class.