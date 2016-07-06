Controller Documentation
========================

## Basic Routing

Basic controller syntax requires that the controller object exist as a .js file under the /application/controllers directory and be named using Pascal case (ie. IndexController.js).  The following is a basic example.

    'use strict';

    class IndexController {

        indexAction(){

        }

    }

By default, the above indexAction will match the route /index/index and /index.  The default action for a non-specified action is index.  To specify another action for example test, use the following.

    'use strict';

    class IndexController {

        indexAction(){

        }

        testAction(){

        }
    }

In this example, the indexAction will still handle all the default routes (ie. /index) however, all routes specified as /index/test will be forwarded to the testAction method.

## Route Rendering

By default, a route will render it's associated view.  In the case of /index/index the renderer attempts to render the index.handlebars template located under the /application/views/scripts/index directory.  You can however change the template behavior within a controller for a specific action using the following.

    indexAction(){
        this.disableRenderer = true;
        this.reponse.render('index/test', this.view);
    }

In this way, the index action now uses the test.handlebars template located under the /application/views/scripts/index directory.  By disabling the renderer, the controller assumes responsibility for rendering the correct view.  The second argument passes in the data to be used with the template.