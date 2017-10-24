### Retrieve all available routes

Assuming you managed to install the REST-Plugin in a localhost environment, then invoking the following command should give you a list of routes:

```bash
curl -X GET http://localhost/Customizing/global/plugins/Services/UIComponent/UserInterfaceHook/REST/api.php/v2/util/routes
```

### OAuth2 Flows

Examples for all supported OAuth2 flows are implemented in the [OAuth2 Demo](https://github.com/hrz-unimr/Ilias.RESTPlugin/tree/master/tools/oauth2demo) or the never [RESTDemo](https://github.com/hrz-unimr/Ilias.RESTPlugin/tree/master/tools/RESTDemo) located under tools.

### Using Routes

Additionally the Admin- and Checkout-Application located unter `apps` and easily reachable from the ILIAS plugin configuration screen implement authentication as well as using routes that require authentication.