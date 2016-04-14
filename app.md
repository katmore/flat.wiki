## Design pattern for routing your applications with flat

A flat application is a logical separation of resource definitions within a flat project.
Multiple applications may exist within a single flat project. 

This document details ideal namespace naming conventions for a flat project.

In the following example, we use the namespace root of "\my_project" for the flat project as a whole, 
and the namespace root of "\my_project\app" for all a project's application resources, and use the
namespace root of "\my_project\app\my_app" for the application in the example below.

* **lib:** _\my_project\app\lib\my_app_
 * The 'lib' namespace should contain non-routable functionality to be shared with the rest of the application, or even to other dependent applications and projects. Ideal for purposes such as defining classes with methods containing business logic.

* **event:** _\my_project\app\event\my_app_
 * The 'event' namespace should contain non-routable event definitions (children of \flat\event) to be used by the rest of the application. Here are the important things that may be done with a flat event:
   * **associate key/value pairs**: Request a key/value pair to be added to the event's data pool. By default, once the value is set the first time for a given key, subsequent creation requests are ignored. Optionally, a flag can be provided to overwrite the value of existing keys.
    * **register the 'handler'**: The 'handler' is a callback function to be invoked each time the event occurs. Only one 'handler' may exist for an event at a given time, and it is set to the last one that has been defined during runtime. A handler will be provided with the event's current data pool. Should the handler return a non-boolean, non-null value, the value will be added to event's current "data pool". Should the handler returns a boolean false value, the event propagation will halt; any listeners  attached to the event will not be invoked. The handler serves as a means to reliably define the "first callback" upon an event being invoked.
    * **attach a 'listener'**: A listener is a callback function to be invoked each time the event occurs. Multiple listeners may be attached to an event. The listener will be provided the event's current data pool. Each listener will be invoked successively in the order they were attached to an event.
    * **trigger the event**: An event 'trigger' will cause an event to be invoked at during runtime. The trigger serves as the only publicly accessible means to cause an event to occur. It is very possible that an event could be defined, have a handler and listeners registered during runtime, and yet the even does not occur. This logic could even be desired.

* **api:** _\my_project\app\api\my_app_
 * The 'api' namespace should contain routable classes defining an application's RESTful API resources; ie: children of the \flat\api class. These classes define for a particular resource (and perhaps elements) what HTTP response is to be given at runtime for depending on the request method and request data.

* **db:** _\my_project\app\db\my_app_
 * The 'db' namespace should contain non-routable database definitions; usually children of the \flat\db class. For example, these could define connection parameters for a mysql, or mongo database. These can optionally be defined in a way to do things like cache the driver instance (for when this may have a performance benefit), etc.

* **tmpl:** _\my_project\app\tmpl\my_app_
 * The 'tmpl' namespace should contain routable template definition classes; ie: children of the \flat\tmpl class. These define could HTML resource location roots, etc. 

* **data:** _\my_project\app\meta_
 * The 'data' namespace should contain non-routable class definitions; usually children of the \flat\data class. These classes are useful for defining data objects. For example, an application could have a data object with properties that correspond to the fields of a web form, and a data object with properties that correspond to the columns of a database table. A map could be defined to populate the form from the database object, and vise versa. This map and two data objects could be used by an application's RESTful API definitions to perform CRUD operations via AJAX form submissions, or alternative, they could be used by a web template controller to do the same without AJAX.

* **meta:** _\my_project\app\meta_
 * The 'meta' namespace should contain routable class definitions that populate object properties (via mapping, string literals, etc.) or trigger events regarding the logical application. Such as a public facing label and/or description of an application, copyright notice, authorship. This could be then accessed by other parts of the application as the route continued.

