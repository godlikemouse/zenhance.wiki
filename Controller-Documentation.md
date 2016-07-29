## Basic Routing

Basic controller syntax requires that the controller object exist as a .js file under the /application/controllers directory and be named using Pascal case (ie. IndexController.js).  The following is a basic example.

    // /application/controllers/IndexController.js

    'use strict';

    class IndexController {

        indexAction(){

        }

    }

By default, the above indexAction will match the route /index/index and /index.  The default action for a non-specified action is index.  To specify another action for example test, use the following.

    // /application/controllers/IndexController.js

    'use strict';

    class IndexController {

        indexAction(){

        }

        testAction(){

        }
    }

In this example, the indexAction will still handle all the default routes (ie. /index) however, all routes specified as /index/test will be forwarded to the testAction method.

## Custom Routing

Custom routes can be defined in the /application/configs/routes.json file.  Each routes entry should be an object with a defined "route", "controller" and "action".  The following is a simple example which takes a custom route of /user/:id and maps it to the UserController and the indexAction.

    // /application/configs/routes.json

    {
        "routes" : [
            {
                "route" : "/user/:id",
                "controller" : "user",
                "action" : "index",
                "verb" : "get"
            }
        ]
    }

The above will match any route which takes the form of /user/12345 and invoke the indexAction method of the UserController.  The matching :id parameter of 12345 is then in turn available to the controller action as a parameter value "this.request.parameters.id".  The "verb" parameter specifies the request verb to acknowledge.  Both the "action" and "verb" parameters are optional and will default to "index" and "all" respectively.  Optionally a "module" name can be specified for module routing, for more information see [Module Routing](#module-routing)

## Route Rendering

By default, a route will render it's associated view.  In the case of /index/index the renderer attempts to render the index.handlebars template located under the /application/views/scripts/index directory.  You can however change the template behavior within a controller for a specific action using the following.

    // /application/controllers/IndexController.js

    indexAction(){
        this.disableRenderer = true;
        this.reponse.render('index/test', this.view);
    }

In this way, the index action now uses the test.handlebars template located under the /application/views/scripts/index directory.  By disabling the renderer, the controller assumes responsibility for rendering the correct view.  The second argument passes in the data to be used with the template.

## Request Parameters

Request parameters are available in the request object as property "parameters".  For example if the url route to the index controller took the default form of /index/index/id/2016, then the parameter "id" would receive the value 2016.  The id would then be accessible from within the controller by accessing this.request.parameters.id.

    // /application/controllers/IndexController.js
    'use strict';

    class IndexController {

        indexAction(){
            var id = this.request.parameters.id;
        }

    }

## Controller Properties

The following is a list of the default properties in every controller.

| Name | Description |
| ---- | ----------- |
| disableRenderer | Defaults to false. This is the flag which disables the default template rendering pipeline. |
| layout | The layout object of the current view. |
| view | This is the default template view information passed to the template rendering pipeline and is accessible within the template. |
| request | This is the current request object, for more information see the [Express documentation](http://expressjs.com/en/api.html) for the request object. |
| response | This is the current response, for more information see the [Express documentation](http://expressjs.com/en/api.html) for the response object. |

## Controller Methods

The following is a list of the default methods in every controller.

### Controller Constructor

By default, a configuration object is passed in giving the constructor access to all of the properties and methods of the current controller instance.  After the constructor, the same configuration properties and methods are available by accessing the "this" instance property.

The config object has the following structure.

    {
        view: {},
        request: ...,
        response: ...,
        layout: ...,
        helpers: ...
    }

The following as an example of config constructor usage.

    // /application/controllers/IndexController.js
    'use strict';

    class IndexController {

        constructor(config){
            config.view.hello = "world";
        }

        indexAction(){
            console.info(this.view.hello); // "world"
        }

    }

This gives the developer the power to control any of the parameters used in the controller such as disabling layouts and renderers to defining new properties and methods.

### layout.setLayout( layout )

Sets the layout to be used with the controller or action.

// /application/controllers/IndexController.js
    'use strict';

    class IndexController {

        indexAction(){
            this.layout.setLayout('tablet');
        }

    }    

The above example sets the layout to "tablet". 

## Module Routing

Modules can be defined to perform special behavior such as REST controllers, AJAX controllers, etc..  Module routes are defined in the /application/config/routes.json file.  The following is a simple example of a JSON REST controller.

    // /application/configs/routes.json

    {
        "routes" : [
            {
                "route" : "/rest/user",
                "module" : "rest",
                "controller" : "user"
            }
        ]
    }

When the above route is resolved it will look for a controller file located at /application/modules/rest/controllers/UserController.js, the module name replaces the path value /application/modules/{module-name}/controllers, the controller specified as "user" requires that a "UserController.js" be used and with no specified action, the default action will be "indexAction".  It is worth mentioning as well that verbs can be used to direct specific method types ("post", "get", etc.) to different handlers in the same way as used by basic routing.  The controller in turn may look something like this.

    // /application/modules/rest/controllers/UserController.js

    'use strict';

    class UserController {

        indexAction(){
            this.disableRenderer = true;
            this.response.json({hello: "world"});
        }

    }

In this way, any route and be used and mapped to a module.