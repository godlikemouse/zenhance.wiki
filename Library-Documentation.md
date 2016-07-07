Make use of the library folder requires the files exist under the /library directory or a subdirectory therein.  Library files are accessed using the library() method for the Zenhance API.  The following example demonstrates a simple "Tools" library class called "Utility".

    // library/Tools/Utility.js
    'use strict';

    class Utility {

        constructor(){
            //do something useful
        }

    }

To access this class from a controller utilize the "zenhance" require and load the library by using the library() method.

    // /application/controllers/IndexController.js
    'use strict';

    var Z = require('zenhance');

    class IndexController {

        indexAction(){
            var utility = new Z.library('Tools/Utility');

            //do something useful with the utility class
        }

    }