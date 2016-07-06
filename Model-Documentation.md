Working with Zenhance models requires that the model be placed under the /application/models directory and be constructed as a valid NodeJS module.  The following is a simple example.

    // User.js
    'use strict';

    class User {

        constructor(){
            this.firstName = "";
            this.lastName = "";
        }

    }

    module.exports = User;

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

As demonstrated above the User model was loaded by using the Z.model( modelName ) method of the Zenhance API.  Under the hood this method call piggybacks on the builtin NodeJS require method but sets the appropriate path location.  Let's next add a constructor with arguments to the User object and invoke it.

    // User.js
    'use strict';

    class User {
        
        constructor(firstName, lastName){
            this.firstName = firstName;
            this.lastName = lastName;
        }

    }

    module.exports = User;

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