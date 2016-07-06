## Default Views

The default view for an action exists under the /application/views/scripts/{controller-name} directory and is named by the action.  For example, if the route is /index/help, then the associated view is help.handlebars (assuming your are using the default handlebars template engine).  The full path for the /index/help example would then be /application/views/scripts/index/help.handlebars.

Views will by default be given the context of the this.view object as populated in the controller.  For an example of this see the [Controller Documentation](Controller-Documentation).