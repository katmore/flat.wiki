## app: namespace unit associated with a flat application.
A flat application is a logical separation of resource definitions within a flat deployment package.
Multiple applications may exist within a single flat deployment package.

Example implementations of the **app** namespace unit; given the logical application name of _my_app_:

* \flat\app\lib\my_app
 * Namespace for common functions, especially business logic, for "my_app".

* \flat\app\api\my_app
 * Namespace for RESTful api definitions for _my_app_.

* \flat\app\db\my_app
 * Namespace for database configurations used by any _my_app_ resource.

* \flat\app\meta\app\my_app
 * Class defining _my_app_'s meta-data; such as copyright, description, name, version, and similar.

* \flat\app\helper\cli\my_app
 * Namespace for _my_app_ command line process route definitions.

* \flat\app\data\my_app
 * Namespace for any generic data object definitions used by any _my_app_ resource.