Apps
Tools
Plugin
RESTController
Gateways


```php
     // Main plugin directory  
  ── Customizing\global\plugins\Services\UIComponent\UserInterfaceHook\REST 
    │   // Contains web-applications (that are independent of ILIAS) that use the plugins REST-Interface  
    ├── apps 
    │   │   // The admin-panel application that controls the plugin settings via the REST-Interface itself  
    │   └── admin 
    │   │   // Demo-application that showcases how to implement all OAuth2 authentification methods 
    │   └── oauth2demo 
    │   // Contains some tools that can be used for development
    ├── tools 
    │   │   // Script that initializes ILIAS and allows easy access to most ILIAS features
    │   └── dev 
    │   │   // IPython shell that can be used to access ILIAS directly
    │   └── ilias-shell 
    │   // The main REST logic, handles all routes, models and optionally views
    ├── RESTController 
    │   // Contains the ILIAS plugin classes
    ├── classes 
    │   │   // Used to handle and display the config UI inside ILIAS. This just start the admin-panel app
    │   └── class.ilRESTConfigGUI.php     │   │   
    │   │   // Setsup plugin name required by ILIAS
    │   └── class.ilRESTPlugin.php 
    │   │   // Unused, required by ILIAS since the plugin acts as an UIHook
    │   └── class.ilRESTUIHookGUI.php 
    │   // Stores all localized strings for the plugin
    ├── lang 
    │   │   // Language file for a specific language-CODE
    │   └── ilias_<CODE>.lang 
    │   // Used by ILIAS for database updates
    ├── sql 
    │   │   // This will be executed when installing/upgrading the plugin
    │   └── dbupdate.php 
    │   // Used by ILIAS to detect plugin data such as version, name and ILIAS version requirements
    └── plugin.php 
```