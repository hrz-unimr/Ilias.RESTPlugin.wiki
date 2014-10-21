ILIAS REST Plugin extensions can be used to enlarge and customize the API for your ILIAS installation in order to enable Restful webservices.

## Installing an existing extension
At current, a template extension is hosted at [https://github.com/disc5/RESTPluginTemplate](https://github.com/disc5/RESTPluginTemplate).

We are considering at current a place where extensions can be exchanged. If you have ideas or if you developed extensions that you want to share with the ILIAS community please let us know.

The procedure of installing an extension is simple. Copy the folder <extension_name> from the repository to the plugin folder Rest/RESTController/extensions/<extension_name>.

## Developing a new extension
### The anatomy of an extension
An extension consists of two parts: a controller and a model.  A controller defines REST endpoints and for each rest endpoint the controller is responsible to process an incoming request, prepare and send an answer to the client. In order to enable reusable and testable code, the business logic is bundled as much as possible in model classes.

![](https://cloud.githubusercontent.com/assets/7113474/3642703/21e810b0-10c6-11e4-8e73-ec2489999d35.PNG)

Thus a controller invokes one or multiple model methods to combine, evaluate and transforming the resulting data into an output format, which by default is json. Models often encapsulate database access or code involving ILIAS objects.

### Folder structure
 The template ([https://github.com/disc5/RESTPluginTemplate](https://github.com/disc5/RESTPluginTemplate)) provides a prototypical implementation for an extension. It provides examplary REST endoints for the typical Create-Read-Update-Delete (CRUD) operations. The folder structure for each extension is the same:

```php
  ── extension_name
    ├── models
    │   └── extension_name_model1.php // one or multiple PHP class files with the suffix php.
    ├── routes
    │   └── extension_name_routes.php // one or multiple files defining SLIM routes aka controllers
    ├── apidoc.html // optional, allows for describing the extension API in human readable format
    └── README.md // for documentation purposes (purpose, features, contact, changelog,...)
```
***
### Securing an endpoint
In the following, we use interchangeably  the terms REST endpoint and SLIM route. There are two principle options to treat a SLIM route. The first option is not to secure a route at all. And the second option is to apply a middleware function that is invoked before the code of a route is being executed. By using middleware functions one is able to control access to a route.
The ILIAS REST plugin provides a  middleware function  located at libs/inc.ilAuthMiddleware.php and is called ‘authenticate’. It provides the following features:
* In case of the token-based authentication (default): the token is checked whether it is valid. This means, it is checked, if it has not been compromised and if this is not the case, it is checked if the timestamp of the token is still valid.
* The permission to enter a route for the current REST client is verified.
For debugging purposes it is possible to endow a route with the middleware function ‘authenticateTokenOnly’, which expects only a valid token and does not account for REST client access permissions. 

#### Examples
1. Using the authenticate middleware function to secure an endpoint.

`$app->get('/v1/users', 'authenticate', function () use ($app) {...`

2. Using no middleware function at all.

`$app->get('/items', function () use ($app) { ...`
***
Note, within the plugin at a request the availability of functionality is arranged in the following order: library functions > (core &) extension models > controllers. This means, models can use library functions, and route definitions can utilize arbitrary model functions. 

### Dependencies between Extensions
Up to now we have not implemented any dependency mechanisms for the extensions to not overcomplicate things.  However, it is possible within the controller of one extension to use the models of other extensions, because all extension models are loaded before the route definition files are loaded.
This structure allows for dealing with following two scenarios (see diagram): 

1. If extensions A and B are located within the same installation, it is possible that extension A can use the routes defined by extension B and it is possible that the controller of extension A can use the models defined in extension B. 

2. If extensions A and B are located at different installations, then extension A can make use of the functionality of extension B  only through the provided endpoints defined by extension B ,i.e. by an API call.

![](https://cloud.githubusercontent.com/assets/7113474/3655208/5b6981c4-1176-11e4-861f-20cb17481950.PNG)

#### Examples
Example for scenario 1: Reusing the code from another extension model, e.g. to provide more functionality. 

Example for scenario 2: Cloning a file from installation 1 to installation 2.
