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