## Logging
### Logging into SLIM Log
#### Within Routes 
    $app->log->debug('...');

#### Within Models 
Since every model (should) extend Libs\RESTModel, the following code snippet can be used:

    self::$app->log->debug('...');

### Logging into ILIAS Log
#### Only within Models
    global $ilLog;
    $ilLog->write('...');

## Reset Plugin
### 1. SQL: Delete Tables
    DROP TABLE IF EXISTS ui_uihk_rest_config,ui_uihk_rest_keymap,ui_uihk_rest_keys,ui_uihk_rest_oauth2,ui_uihk_rest_perm;

### 2. SQL: Reset Plugin Information
    DELETE FROM il_plugin WHERE name='REST';