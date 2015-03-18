###General
The built-in OAuth2 component of the plugin plays an important role for authorization and authentication. Besides the possibility of using client certificates, the OAuth2 mechanism enables the development of client applications that use the API provided by the REST endpoints in a similar fashion as can be found at major platforms like google or facebook.

* A good overview about OAuth2 can be found [here](http://tutorials.jenkov.com/oauth2/index.html).
* A list of different grant types can be found [here](http://bshaffer.github.io/oauth2-server-php-docs/grant-types/authorization-code/).
* Specifications: [rfc6749](http://tools.ietf.org/html/rfc6749) and [rfc6750](http://tools.ietf.org/html/rfc6750).

###Demo
An OAuth2 demo showcasing all available methods for gaining a bearer token can be found under
*${REST_PLUGIN_DIR}*/apps/html5/demos/oauth2demo/start.php

This demo application requires a valid api_key and secret in order to generate correct HTTP-Requests that talk to the plugins OAuth-REST-API. This settings can be changed via the *config.ini.php* inside the same directory.

###Examples

**Retrieve an OAuth 2.0 Access Token**

    curl -X POST http://localhost/restplugin.php/v1/oauth2/token -d "grant_type=password&api_key=apollon&username=root&password=homer"
    > {  
    >    "access_token":"<TOKEN>",
    >    "expires_in":1800,
    >    "token_type":"bearer",
    >    "scope":null
    > }
    
**Use your OAuth 2.0 Access Token**

    curl -H "Authorization: Bearer <TOKEN>" http://localhost/restplugin.php/dev/hello
    > {  
    >    "status":"success",
    >    "msg":"Hello @ 1234567890",
    >    "referer":null,
    >    "host":"localhost"
    > }