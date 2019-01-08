Flow to backup the node-red-files from your node-red user directory. The dsm will go through 3 steps:

1. delete the old zip file
2. zip all the files to a zip-file, filename `yyy-mm-ddThhmmss_nr.zip`
3. output a msg ready to feed a dropbox node

![backup](https://user-images.githubusercontent.com/5056710/46580317-b211a600-ca22-11e8-84ad-3604b2611f69.png)

### Configuration

```
{
    "currentState": "step1",
    "states": {
        "step1": {
            "start": "step2",
            "reset": "step1"
        },
        "step2": {
            "zip": "step3",
            "reset": "step1"
        },
        "step3": {
            "upload": "step1",
            "reset": "step1"
        }
    },
    "data": {
    },
    "methods": {
        "init": [
            "sm.data.udir = RED.settings.userDir + '/';"
        ],
        "start": [
            "/* delete old zip file */",
            "var fs = require('fs');",
            "var zipfile = sm.data.udir+'node-red.zip';",
            "",
            "fs.unlink(zipfile, function (err) {",
            "   if (err) {",
            "       node.warn('no file '+zipfile);",
            "   }",
            "   resume('zip', msg);",
            "});",
            "sm.fill = 'grey';",
            "sm.text = 'deleting';",
            "output = false;"
        ],
        "zip": [
            "var hostname = require('os').hostname();",
            "var pre = ' ' + sm.data.udir;",
            "var cmd = 'zip';",
            "cmd += pre + 'node-red.zip';",
            "cmd += pre + 'flows_'+hostname+'.json';",
            "cmd += pre + 'flows_'+hostname+'_cred.json';",
            "cmd += pre + '.config.json';",
            "cmd += pre + '.sessions.json';",
            "cmd += pre + 'settings.js';",
            "cmd += pre + 'package.json';",
            "cmd += pre + 'package-lock.json';",
            "cmd += pre + 'context/*';",
            "var exec = require('child_process').exec;",
            "exec(cmd, function(error, stdout, stderr) {",
            "   if (error) {",
            "       node.warn(error);",
            "   } else {",
            "       resume('upload', msg);",
            "   }",
            "});",
            "sm.fill = 'grey';",
            "sm.text = 'zipping';",
            "output = false;"
        ],
        "upload": [
            "sm.ts = timestamp().slice(0,-4).replace(/:/g,'');",
            "var hostname = require('os').hostname();",
            "msg.filename = hostname+'/' + sm.ts + '_nr.zip';",
            "msg.localFilename = sm.data.udir+'node-red.zip';",
            "sm.fill = 'green';",
            "sm.text = sm.ts;"
        ],
        "reset": [
            "sm.fill = 'grey';",
            "sm.text = 'reset';",
            "output = false;"
        ],
        "status": {
            "fill": {
                "get": "sm.fill"
            },
            "shape": "dot",
            "text": {
                "get": "sm.text"
            }
        }
    }
}
```

### Flow

```
[{"id":"d422600.34734a","type":"dsm","z":"6ff0723.8c6b78c","name":"backup","sm_config":"{\n    \"currentState\": \"step1\",\n    \"states\": {\n        \"step1\": {\n            \"start\": \"step2\",\n            \"reset\": \"step1\"\n        },\n        \"step2\": {\n            \"zip\": \"step3\",\n            \"reset\": \"step1\"\n        },\n        \"step3\": {\n            \"upload\": \"step1\",\n            \"reset\": \"step1\"\n        }\n    },\n    \"data\": {\n    },\n    \"methods\": {\n        \"init\": [\n            \"sm.data.udir = RED.settings.userDir + '/';\"\n        ],\n        \"start\": [\n            \"/* delete old zip file */\",\n            \"var fs = require('fs');\",\n            \"var zipfile = sm.data.udir+'node-red.zip';\",\n            \"\",\n            \"fs.unlink(zipfile, function (err) {\",\n            \"   if (err) {\",\n            \"       node.warn('no file '+zipfile);\",\n            \"   }\",\n            \"   resume('zip', msg);\",\n            \"});\",\n            \"sm.fill = 'grey';\",\n            \"sm.text = 'deleting';\",\n            \"output = false;\"\n        ],\n        \"zip\": [\n            \"var hostname = require('os').hostname();\",\n            \"var pre = ' ' + sm.data.udir;\",\n            \"var cmd = 'zip';\",\n            \"cmd += pre + 'node-red.zip';\",\n            \"cmd += pre + 'flows_'+hostname+'.json';\",\n            \"cmd += pre + 'flows_'+hostname+'_cred.json';\",\n            \"cmd += pre + '.config.json';\",\n            \"cmd += pre + '.sessions.json';\",\n            \"cmd += pre + 'settings.js';\",\n            \"cmd += pre + 'package.json';\",\n            \"cmd += pre + 'package-lock.json';\",\n            \"cmd += pre + 'context/*';\",\n            \"var exec = require('child_process').exec;\",\n            \"exec(cmd, function(error, stdout, stderr) {\",\n            \"   if (error) {\",\n            \"       node.warn(error);\",\n            \"   } else {\",\n            \"       resume('upload', msg);\",\n            \"   }\",\n            \"});\",\n            \"sm.fill = 'grey';\",\n            \"sm.text = 'zipping';\",\n            \"output = false;\"\n        ],\n        \"upload\": [\n            \"sm.ts = timestamp().slice(0,-4).replace(/:/g,'');\",\n            \"var hostname = require('os').hostname();\",\n            \"msg.filename = hostname+'/' + sm.ts + '_nr.zip';\",\n            \"msg.localFilename = sm.data.udir+'node-red.zip';\",\n            \"sm.fill = 'green';\",\n            \"sm.text = sm.ts;\"\n        ],\n        \"reset\": [\n            \"sm.fill = 'grey';\",\n            \"sm.text = 'reset';\",\n            \"output = false;\"\n        ],\n        \"status\": {\n            \"fill\": {\n                \"get\": \"sm.fill\"\n            },\n            \"shape\": \"dot\",\n            \"text\": {\n                \"get\": \"sm.text\"\n            }\n        }\n    }\n}","x":260,"y":760,"wires":[["1c27c980.3a7d37"]]},{"id":"aeceefee.bf86f","type":"inject","z":"6ff0723.8c6b78c","name":"backup","topic":"start","payload":"","payloadType":"date","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":110,"y":760,"wires":[["d422600.34734a"]]},{"id":"1c27c980.3a7d37","type":"debug","z":"6ff0723.8c6b78c","name":"","active":true,"tosidebar":true,"console":false,"tostatus":false,"complete":"true","x":430,"y":700,"wires":[]},{"id":"bc39861d.e5ba68","type":"inject","z":"6ff0723.8c6b78c","name":"reset","topic":"reset","payload":"","payloadType":"date","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":110,"y":800,"wires":[["d422600.34734a"]]},{"id":"80399440.cedc68","type":"comment","z":"6ff0723.8c6b78c","name":"dropbox node","info":"","x":450,"y":760,"wires":[]}]
```