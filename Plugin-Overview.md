##Basic Overview

This repository can be divided into certain distinct blocks that are more (or less) indipendent of each other.

This include the 
Apps
Tools
Plugin
RESTController
Gateways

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
    │   └── admin 
    │   │   // Demo-application that showcases how to implement all OAuth2 
    |   |   // authentification methods .
    │   └── oauth2demo 
    │
    │   // Contains some tools that can be used for development.
    ├── tools 
    │   │   // Contains a script that initializes ILIAS and allows easy 
    │   │   // access to most ILIAS features.
    │   └── dev 
    │   │   // Contains the IPython shell that can be used to access 
    │   │   // ILIAS directly.
    │   └── ilias-shell 
    │
    │   // Contains the main REST logic. Handles all routes, models and
    │   // optionally views.
    ├── RESTController 
    │   │   // All RESTPlugin extensions should be placed inside this folder
    │   │   // following a certain sub-folder structure.
    │   └── extensions
    │   │   │   // Each extension should be inside its own sub-folder,
    │   │   |   // preferably using a unique, descriptive name.
    │   │   └── <Extension-Name>
    │   │   │   │   // Extension models should go into this folder, 
    │   │   │   │   // See "Extensions" (Wiki) for details.
    │   │   │   │   // In short Models should include all logic.
    │   │   │   └── models
    │   │   │   │   // Extension routes should go into this folder, 
    │   │   │   │   // See "Extensions" (Wiki) for details.
    │   │   │   │   // In short Routes should use models to build responses.
    │   │   │   └── routes
    │   │   │   │   // [Optional] If your route requires to render HTML
    │   │   │   │   // instead of create a REST response, templates should
    │   │   │   │   // be places inside this folder and "rendered" using
    │   │   │   │   // the Slim-Framework via \Slim\Views.
    │   │   │   └── [views]
    │   │   │   │   // A short desciption of the extension (using github
    │   │   │   │   // markdown wiki-language)
    │   │   │   └── readme.md
    │   │   │   │   // A full human-readable API documentation, preferably
    │   │   │   │   // directly generated from your Routes using JAVADOC
    │   │   │   │   // and doxygen.
    │   │   │   └── apidoc.html
    │   |   |
    │   │   └── ...
    │   │
    │   |   // Ths folder contains all core extensions, eg. those required 
    │   │   // by the admin-panel.
    │   └── core
    │   │   └── ...
    │   |
    │   │   // Common code shared by all (core) extensions. This includes
    │   │   // stuff like token generation, authentification and unified
    │   │   // response- and request code, ILIAS integration via Login 
    │   │   // and SOAP.
    │   └── libs
    │   │   // Integrated (and slightly modified) Slim-Framework
    │   └── Slim
    │   │   // Slim-Framework application that manages all routes, enables
    │   │   // debugging and provides views, etc.
    │   └── app.php
    │ 
    │   // Contains the ILIAS-Plugin's classes.
    │   // (required by ILIAS plugin infastructure)
    ├── classes 
    │   │   // Used to handle and display the config UI inside ILIAS. This 
    │   │   // just start the admin-panel app.
    │   └── class.ilRESTConfigGUI.php
    │   │   // Stores plugin name is required by ILIAS.
    │   └── class.ilRESTPlugin.php 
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