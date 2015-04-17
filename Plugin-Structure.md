##Basic Overview

This plugin structure can be divided into certain logic segments:
* The *RESTController* (everything inside the RESTController folder) that handels all REST logic, 
such as managing routes, fetching data from ILIAS, handling authentification using tokens, interpreting REST calls and generating REST responses. The *RESTController* itself can also be devided into further logic segments:
  * Core routes (core folder) that are required for the *admin-panel*, authorisation as well as authentification.
  * The *RESTController* can be extended using extensions (extensions folder).
  * Common code (libs folder) that is useful for multiple routes/extensions.
* The *ILIAS-Plugin* (plugin.php, sql-, lang- and classes-folders) that allows ILIAS to manage the  *RESTController* to a certain degree.
This mainly includes access to the *admin-panel* application and allowing the plugin to be disabled.
* The *gateway[s]* (gateways folder, especially gatesways/restplugin.php) that initialize *ILIAS* and load the *RESTController* (RESTController/app.php), thus allowing a client to  make REST calls via this gateway.
* *Applications* using the REST interface (everything inside the apps folder).  
  * The *admin-panel* which is build via *HTML5, jQuery, AngularJS* and certain other libraries and allows to manage client access-rights (*API-Keys, secrets, authentification methods, route permissions*) for the *RESTPlugin*.  
  * A *demo* application showcasing all possible methods to gain access-tokens using OAuth2.
* Some *development tools* (tools folder) allow easy "under the hood" access to ILIAS and the plugin itself.

##Folder Structure

```php
     // Main plugin directory.
  ── Customizing\global\plugins\Services\UIComponent\UserInterfaceHook\REST 
    │   // Contains web-applications that are independent of ILIAS and use
    │   // the plugins REST-Interface.
    ├── apps 
    │   │   // The admin-panel application that controls plugin settings 
    |   |   // by using its own REST-Interface.
    │   │   // The admin-panel uses various JavaScript and CSS libraries to
    │   │   // improve quality and to prevent reinventing the wheel.
    │   │   // Libs: AngularJS & Plugins, jQuery, LESS, Modernizr, Animate.css
    │   │   // Bootstrap.css, normalize.css, html5-poilerplates, etc.
    │   ├── admin 
    │   │   // Demo-application that showcases how to implement all OAuth2 
    |   |   // authentification methods .
    │   └── oauth2demo 
    │
    │   // Contains some tools that can be used for development.
    ├── tools 
    │   │   // Contains a script that initializes ILIAS and allows easy 
    │   │   // access to most ILIAS features.
    │   ├── dev 
    │   │   // Contains the IPython shell that can be used to access 
    │   │   // ILIAS directly.
    │   └── ilias-shell 
    │
    │   // Contains the main REST logic. Handles all routes, models and
    │   // optionally views.
    ├── RESTController 
    │   │   // All RESTPlugin extensions should be placed inside this folder
    │   │   // following a certain sub-folder structure.
    │   ├── extensions
    │   │   │   // Each extension should be inside its own sub-folder,
    │   │   |   // preferably using a unique, descriptive name.
    │   │   ├── <Extension-Name>
    │   │   │   │   // Extension models should go into this folder, 
    │   │   │   │   // See "Extensions" (Wiki) for details.
    │   │   │   │   // In short Models should include all logic.
    │   │   │   ├── models
    │   │   │   │   // Extension routes should go into this folder, 
    │   │   │   │   // See "Extensions" (Wiki) for details.
    │   │   │   │   // In short Routes should use models to build responses.
    │   │   │   ├── routes
    │   │   │   │   // [Optional] If your route requires to render HTML
    │   │   │   │   // instead of create a REST response, templates should
    │   │   │   │   // be places inside this folder and "rendered" using
    │   │   │   │   // the Slim-Framework via \Slim\Views.
    │   │   │   ├── [views]
    │   │   │   │   // A short desciption of the extension (using github
    │   │   │   │   // markdown wiki-language)
    │   │   │   ├── readme.md
    │   │   │   │   // A full human-readable API documentation, preferably
    │   │   │   │   // directly generated from your Routes using JAVADOC
    │   │   │   │   // and doxygen.
    │   │   │   └── apidoc.html
    │   |   |
    │   │   └── ...
    │   │
    │   |   // Ths folder contains all core extensions, eg. those required 
    │   │   // by the admin-panel.
    │   ├── core
    │   │   └── ...
    │   |
    │   │   // Common code shared by all (core) extensions. This includes
    │   │   // stuff like token generation, authentification and unified
    │   │   // response- and request code, ILIAS integration via Login 
    │   │   // and SOAP.
    │   ├── libs
    │   │   // Integrated (and slightly modified) Slim-Framework
    │   ├── Slim
    │   │   // Slim-Framework application that manages all routes, enables
    │   │   // debugging and provides views, etc.
    │   └── app.php
    │ 
    │   // Contains the ILIAS-Plugin's classes.
    │   // (required by ILIAS plugin infastructure)
    ├── classes 
    │   │   // Used to handle and display the config UI inside ILIAS. This 
    │   │   // just start the admin-panel app.
    │   ├── class.ilRESTConfigGUI.php
    │   │   // Stores plugin name is required by ILIAS.
    │   ├── class.ilRESTPlugin.php 
    │   │   // Unused, but required by ILIAS since the plugin acts as an UIHook.
    │   └── class.ilRESTUIHookGUI.php 
    │
    │   // Stores all localized strings for the ILIAS-Plugin.
    ├── lang 
    │   │   // Language file for a specific language-CODE.
    │   └── ilias_<CODE>.lang 
    │
    │   // ILIAS database update files need to be stored here.
    ├── sql 
    │   │   // This will be executed when installing/upgrading the plugin.
    │   └── dbupdate.php 
    │
    │   // Used by ILIAS to detect plugin data such as version, name and
    │   // ILIAS version requirements.
    └── plugin.php 
```

##Auto-Loading:

All routes (files) that are stored using the above folder-structure will be loaded (included) automatically during **run()**, since all routes need to be available in order to match the request-url to the correct route.

Models on the other hand will be loaded "on-demand" using a customized PSR-0 auto-loader, which works as follows:
* Any class inside the **\RESTController\libs\*** namespace will be searched in the *REST/RESTController/libs/* directory using its classname as filename.
* Any class inside the **\RESTController\core\*** namespace will be searched in the *REST/RESTController/core/***/models/* directory using its classname as filename.
* Any class inside the **\RESTController\extensions\*** namespace will be searched in the */REST/RESTController/extensions/***/models/* directory using its classname as filename.
* Any class inside the **\RESTController\**** namespace that is not found by one of the above methods is forwarded to the Slim-Framework auto-loader, but with the **\RESTController\** stripped from its namespace.
* Any class not inside the **\RESTController\**** namespace will be loaded using the Slim-Framework auto-loader, which basically treats namespaces as folders, using the classname as filename.

You can of course add your own auto-loader using *[spl_autoload_register](http://php.net/manual/en/function.spl-autoload-register.php)*.

##Environment
The Slim-Framework provides a (global singleton) environment which can be accessed using `\Slim\Slim::getInstance()->environment()`. For a basic overview see [Documentation](http://docs.slimframework.com/environment/overview/).

The RESTController also inserts some variables into this environment, such as:
* 'client_id' - TODO: Where is this set?! (app.php, AuthMiddleware.php, ilias.ini.php->clients->default)
* app_directory - TODO: ...
* When using one of the provided authentification middlewares (REST\RESTController\libs\AuthMiddleware), which require a valid access token, the following variables will also be available:
  * 'user' - The user that is stored inside the token
  * 'api_key' - The api-key that is stored inside the token
  * 'token' - The complete token found by the middleware

##Sending a response (WIP)
* Exceptions (RESTException oder custom)
* $app->halt();
* $app->success();
* Explain RESTResponse methods & fields
* Wann/Welche methode und was macht sie?!

##Extracting request data (WIP)
* Explain RESTRequest methods & fields

##Coding style & documentation
* Design Rules (PSR, etc.)
* http://stackoverflow.com/questions/12445972/stop-using-global-in-php
* http://stackoverflow.com/questions/5166087/php-global-in-functions
* http://tomnomnom.com/posts/why-global-state-is-the-devil-and-how-to-avoid-using-it
* http://c2.com/cgi/wiki?GlobalVariablesAreBad
* http://en.wikipedia.org/wiki/SOLID_%28object-oriented_design%29
* http://en.wikipedia.org/wiki/Code_smell
* http://en.wikipedia.org/wiki/GRASP_(object-oriented_design)