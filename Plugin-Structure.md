Apps
Tools
Plugin
RESTController
Gateways


```php
  ── Customizing\global\plugins\Services\UIComponent\UserInterfaceHook\REST // Main plugin directory  
    ├── apps // Contains web-applications (that are independent of ILIAS) that use the plugins REST-Interface  
    │   └── admin // The admin-panel application that controls the plugin settings via the REST-Interface itself  
    │   └── oauth2demo // Demo-application that showcases how to implement all OAuth2 authentification methods 
    ├── tools // Contains some tools that can be used for development
    │   └── dev // Script that initializes ILIAS and allows easy access to most ILIAS features
    │   └── ilias-shell // IPython shell that can be used to access ILIAS directly
    ├── RESTController // The main REST logic, handles all routes, models and optionally views

    ├── classes // Contains the ILIAS plugin classes
    │   └── class.ilRESTConfigGUI.php // Used to handle and display the config UI inside ILIAS. This just start the admin-panel app
    │   └── class.ilRESTPlugin.php // Setsup plugin name required by ILIAS
    │   └── class.ilRESTUIHookGUI.php // Unused, required by ILIAS since the plugin acts as an UIHook
    ├── lang // Stores all localized strings for the plugin
    │   └── ilias_<CODE>.lang // Language file for a specific language-CODE
    ├── sql // Used by ILIAS for database updates
    │   └── dbupdate.php // This will be executed when installing/upgrading the plugin
    └── plugin.php // Used by ILIAS to detect plugin data such as version, name and ILIAS version requirements
```