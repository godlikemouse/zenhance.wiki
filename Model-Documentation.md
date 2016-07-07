##Models

Working with Zenhance models requires that the model be placed under the /application/models directoryor a subdirectory therein.  The following is a simple example.

    // User.js
    'use strict';

    class User {

        constructor(){
            this.firstName = "";
            this.lastName = "";
        }

    }

This is an understandably simple class but it will work to show how the model system works.  This file exists at /application/models/User.js and is access within a controller by using the Zenhance API model method.  Let's look at how to access the model from a controller.

    // IndexController.js
    'use strict';

    var Z = require('zenhance');

    class IndexController {
    
        indexAction(){
            var user = new (Z.model('User'));

            //do something important with the user model
            console.info(user);
        }
    }

As demonstrated above the User model was loaded by using the Z.model( modelName ) method of the Zenhance API.  Let's next add a constructor with arguments to the User object and invoke it.

    // User.js
    'use strict';

    class User {
        
        constructor(firstName, lastName){
            this.firstName = firstName;
            this.lastName = lastName;
        }

    }

Now let's call it in the controller passing a first and last name.

    // IndexController.js
    'use strict';

    var Z = require('zenhance');

    class IndexController {
    
        indexAction(){
            var user = new (Z.model('User'))('Bob', 'Dobalina');

            //do something important with the user model
            console.info(user);
        }
    }

The User model was once again instantiated but this time we passed first name 'Bob' and last name 'Dobalina' to the constructor.  Also, if you remember that song, it's now stuck in your head.

## Subdirectory Models

Models placed in a subdirectory under the /application/models directory can be access as one might expect by passing the subdirectory path to the model() method.  The following example shows how one would access the "Rake" model under the subdirectory of "Tools".

    // IndexController.js
    'use strict';

    var Z = require('zenhance');

    class IndexController {
    
        indexAction(){
            var rake = new (Z.model('Tools/Rake'));

            //do something important with the rake model
            console.info(rake);
        }
    }

Keep in mind that individual operating systems may make the case sensitive, so be aware of the case you are using for both the subdirectories as well as the model file names.