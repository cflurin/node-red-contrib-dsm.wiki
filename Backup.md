Flow to backup the node-red-files from your node-red user directory. The dsm will go trough 3 steps:

1. delete the old zip file
2. zip all the files to a zip-file, filename `yyy-mm-ddThhmmss_nr.zip`
3. output a msg ready to feed a dropbox node

**Note: version 0.12.2 or newer is required.**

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
        "udir": ".node-red/"
    },
    "methods": {
        "init": [
            "sm.hostname = require('os').hostname();",
            "sm.exec = require('child_process').exec;",
            "sm.fs = require('fs');"
        ],
        "start": [
            "/* delete old zip file */",
            "var zipfile = sm.data.udir+'node-red.zip';",
            "",
            "sm.fs.unlink(zipfile, function (err) {",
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
            "var udir = sm.data.udir;",
            "var f = [];",
            "var i = 0;",
            "f[i++] = udir+'node-red.zip ';",
            "f[i++] = udir+'flows_'+sm.hostname+'.json ';",
            "f[i++] = udir+'flows_'+sm.hostname+'_cred.json ';",
            "f[i++] = udir+'.config.json ';",
            "f[i++] = udir+'.sessions.json ';",
            "f[i++] = udir+'settings.js ';",
            "f[i++] = udir+'package.json ';",
            "f[i++] = udir+'package-lock.json ';",
            "var cmd = 'zip ';",
            "for (var k in f) {",
            "   cmd = cmd + f[k];",
            "}",
            "sm.exec(cmd, function(error, stdout, stderr) {",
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
            "msg.filename = sm.hostname+'/' + sm.ts + '_nr.zip';",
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
[{"id":"4aa0d830.9de9c8","type":"dsm","z":"85cbcdb3.ef251","name":"backup","sm_config":"{\n    \"currentState\": \"step1\",\n    \"states\": {\n        \"step1\": {\n            \"start\": \"step2\",\n            \"reset\": \"step1\"\n        },\n        \"step2\": {\n            \"zip\": \"step3\",\n            \"reset\": \"step1\"\n        },\n        \"step3\": {\n            \"upload\": \"step1\",\n            \"reset\": \"step1\"\n        }\n    },\n    \n    \"data\": {\n        \"udir\": \".node-red/\"\n    },\n    \"methods\": {\n        \"init\": [\n            \"sm.hostname = require('os').hostname();\",\n            \"sm.exec = require('child_process').exec;\",\n            \"sm.fs = require('fs');\"\n        ],\n        \"start\": [\n            \"/* delete old zip file */\",\n            \"var zipfile = sm.data.udir+'node-red.zip';\",\n            \"\",\n            \"sm.fs.unlink(zipfile, function (err) {\",\n            \"   if (err) {\",\n            \"       node.warn('no file '+zipfile);\",\n            \"   }\",\n            \"   resume('zip', msg);\",\n            \"});\",\n            \"sm.fill = 'grey';\",\n            \"sm.text = 'deleting';\",\n            \"output = false;\"\n        ],\n        \"zip\": [\n            \"var udir = sm.data.udir;\",\n            \"var f = [];\",\n            \"var i = 0;\",\n            \"f[i++] = udir+'node-red.zip ';\",\n            \"f[i++] = udir+'flows_'+sm.hostname+'.json ';\",\n            \"f[i++] = udir+'flows_'+sm.hostname+'_cred.json ';\",\n            \"f[i++] = udir+'.config.json ';\",\n            \"f[i++] = udir+'.sessions.json ';\",\n            \"f[i++] = udir+'settings.js ';\",\n            \"f[i++] = udir+'package.json ';\",\n            \"f[i++] = udir+'package-lock.json ';\",\n            \"var cmd = 'zip ';\",\n            \"for (var k in f) {\",\n            \"   cmd = cmd + f[k];\",\n            \"}\",\n            \"sm.exec(cmd, function(error, stdout, stderr) {\",\n            \"   if (error) {\",\n            \"       node.warn(error);\",\n            \"   } else {\",\n            \"       resume('upload', msg);\",\n            \"   }\",\n            \"});\",\n            \"sm.fill = 'grey';\",\n            \"sm.text = 'zipping';\",\n            \"output = false;\"\n        ],\n        \"upload\": [\n            \"sm.ts = timestamp().slice(0,-4).replace(/:/g,'');\",\n            \"msg.filename = sm.hostname+'/' + sm.ts + '_nr.zip';\",\n            \"msg.localFilename = sm.data.udir+'node-red.zip';\",\n            \"sm.fill = 'green';\",\n            \"sm.text = sm.ts;\"\n        ],\n        \"reset\": [\n            \"sm.fill = 'grey';\",\n            \"sm.text = 'reset';\",\n            \"output = false;\"\n        ],\n        \"status\": {\n            \"fill\": {\n                \"get\": \"sm.fill\"\n            },\n            \"shape\": \"dot\",\n            \"text\": {\n                \"get\": \"sm.text\"\n            }\n        }\n    }\n}\n","x":260,"y":320,"wires":[["d51f807f.762a2"]]},{"id":"5b412a43.111a94","type":"inject","z":"85cbcdb3.ef251","name":"backup","topic":"start","payload":"","payloadType":"date","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":110,"y":320,"wires":[["4aa0d830.9de9c8"]]},{"id":"d51f807f.762a2","type":"debug","z":"85cbcdb3.ef251","name":"","active":true,"tosidebar":true,"console":false,"tostatus":false,"complete":"true","x":430,"y":260,"wires":[]},{"id":"6fff63e4.07350c","type":"inject","z":"85cbcdb3.ef251","name":"reset","topic":"reset","payload":"","payloadType":"date","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":110,"y":360,"wires":[["4aa0d830.9de9c8"]]},{"id":"535e8e02.053c9","type":"comment","z":"85cbcdb3.ef251","name":"dropbox node","info":"","x":450,"y":320,"wires":[]}]
```