## Default Views

The default view for an action exists under the /application/views/scripts/{controller-name} directory and is named by the action.  For example, if the route is /index/help, then the associated view is help.handlebars (assuming your are using the default handlebars template engine).  The full path for the /index/help example would then be /application/views/scripts/index/help.handlebars.

Views will by default be given the context of the this.view object as populated in the controller.

    'use strict';

    class IndexController {

        indexAction(){
            this.view.title = 'Welcome to Zenhance';
            this.view.description = 'Looks like everything is working as expected.';
        }

    }

In this example, the view object is receiving to new string variables, title and description.  Any information passed to the view will be accessible within the default view template.

Utilizing the view information within the template easy simple.

    <h1>{{title}}</h1>
    <p>{{description}}</p>

For more information on template syntax and documentation for Handlebars please see the [Handlebars documentation](http://handlebarsjs.com/).

## Partials

To include a partial for use in a template, create a template file under the /application/views/scripts/partials directory or under a subdirectory therein.  For example, let's assume we wanted to include a header.template file and to keep things organized let's put this under a global directory.  The header.template full path would then be /application/views/scripts/partials/global/header.template.

Inclusion of the partial within a template makes use of a custom partial helper method added to the Handlebars template engine.

    {{partial 'global/header'}}

This would include the header.template file we just created.  Information can be passed to the partial as either key=value arguments or as an object added to the view from the controller.  Let's assume that the controller added the following.

    indexAction(){
        this.view.headerData = {...};
    }

Assume that headerData is an object containing some set of information.  This can then be passed to the header partial in the following manner.

    {{partial 'global/header' headerData}}

Information can also be passed by key=value pairs.

    {{partial 'global/header' bright=true wide=false}}

For more information on passing arguments to Handlebars templates please see the [Handlebars documentation](http://handlebarsjs.com/).