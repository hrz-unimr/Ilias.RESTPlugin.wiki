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
    UPDATE il_plugin SET `last_update_version` = '0', `db_version` = '1' WHERE component_type = 'Services' AND component_name = 'UIComponent' AND slot_id = 'uihk' AND name = 'REST';