## Logging
### Logging into SLIM Log
#### Within Routes 
    $app->log->debug('...');

#### Within Models 
Since every model (should) extend Libs\RESTModel, the following code snippet can be used:

    self::getApp()->log->debug('...');

### Logging into ILIAS Log
#### Only within Models
    global $ilLog;
    $ilLog->write('...');

## Misc
* Database table names (in ILIAS) should not exceed 22 characters.