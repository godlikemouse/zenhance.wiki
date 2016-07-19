## Built In Helpers
* [headScript()](Helpers-Documentation#registryheadscript)
* [headLink()](Helpers-Documentation#registryheadlink)

Helpers are functions used in controllers and views.  Custom helpers can be introduced through the Registry.  For more information on the Registry see the [Registry Documentation](Registry-Documentation).

    // /application/Bootstrap.js

    var Z = require('zenhance');

    initSomething(){
        console.info(Z.registry.helpers);
    }

The above example shows how to view the currently defined helpers.

## registry.headLink()

Method for retrieving the headLink object.

    // /application/Bootstrap.js

    var Z = require('zenhance');

    initSomething(){
        console.info(Z.registry.helpers.headLink());
    }

The above example will display the head link object.

## registry.headLink().setStylesheet( href, media, attrs )

_href_ - the stylesheet location.
_media_ - the media attribute. (default: "screen")
_attrs_ - attributes object for which all properties will be added to the rendered link tag.

Method for setting a stylesheet in the headLink object.  This can be used for adding for example css files at the controller level.

    // /application/controllers/IndexController.js

    var Z = require('zenhance');

    indexAction(){
        this.helpers.headLink().setStylesheet('/public/css/my-file.css');
    }

The above example will add the /public/css/my-file.css to the head link which can then be used in the view file.

    // /application/views/scripts/index/index.handlebars

    <html>
        <head>
            {{helpers.headLink}}
        </head>
        ...
    </html>

The above example will render all script files currently in the headLink object.

## registry.headScript()

Method for retrieving the headScript object.

    // /application/Bootstrap.js

    var Z = require('zenhance');

    initSomething(){
        console.info(Z.registry.helpers.headScript());
    }

The above example will display the head script object.

## registry.headScript().setScript( src, type, attrs )

_src_ - the script source location.
_type_ - the script type (default: "text/javascript")
_attrs_ - attributes object for which all properties will be added to the rendered script tag.

Method for setting a script file in the head script.  This can be used for adding for example JavaScript files at the controller level.

    // /application/controllers/IndexController.js

    var Z = require('zenhance');

    indexAction(){
        this.helpers.headScript().setScript('/public/js/my-file.js');
    }

The above example will add the /public/js/my-file.js to the head script which can then be used in the view file.

    // /application/views/scripts/index/index.handlebars

    <html>
        <head>
            {{helpers.headScript}}
        </head>
        ...
    </html>

The above example will render all script files currently in the headScript object.

## Custom Helpers

Custom helpers can be defined by adding a function to the helpers registry object.

    // /application/Bootstrap.js

    var Z = require('zenhance');

    initMyHelper(){
        Z.registry.helpers.myHelper = function(value){
            return `This is from myHelper: ${value}`;
        }
    }    

The above example defines a new custom helper called myHelper, which can then be used in the view.

    // /application/views/scripts/index/index.handlebars

    <html>
        <head>...</head>
        <html>
            {{helpers.myHelper 'Hello World'}}
        </html>
    </html>

The above view code will render out "This is from myHelper: Hello World".