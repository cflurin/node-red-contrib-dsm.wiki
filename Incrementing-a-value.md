Incrementing a value can be used e.g. to turn on a light incrementing the brightness from 0 to 100 by a step of 10.

**Note: version 0.10.1 or higher required.**

![increment](https://user-images.githubusercontent.com/5056710/43603964-cee831e8-9694-11e8-8545-dc137c1ec72a.png)
### Configuration

```
{
    "currentState": "stopped",
    "states": {
        "stopped": {
            "start": "running"
        },
        "running": {
            "run": "running",
            "end": "stopped"
        }
    },
    "data": {
      "start": true,
      "step": 10
    },
    "methods": {
        "start":  [
            "if (sm.data.start) {",
            "   msg.topic = 'run';",
            "   node.send(msg);",
            "   node.emit('input', msg);",
            "}"
        ],
        "run": [
            "if (msg.payload.brightness < 100) {",
            "   msg.payload.brightness = msg.payload.brightness + sm.data.step;",
            "   if (msg.payload.brightness > 100) msg.payload.brightness=100;",
            "   msg.topic = 'run';",
            "   sm.data.start = false;",
            "} else {",
            "   msg.topic = 'end';",
            "   sm.data.start = true;",
            "}",
            "timeout.interval = setTimeout(function() {",
            "   if (msg.topic !== 'end') node.send(msg);",
            "   node.emit('input', msg);",
            "}, 1000);"           
        ],
        "onAfterTransition": "output=false;",
        "status": {
            "fill": {
                "get": "sm.currentState === 'running' ? 'green' : 'grey'"
            },
            "shape": "dot",
            "text": {
                "get": "sm.currentState"
            }
        }
    }
}
```

### Flow

```
[{"id":"a4a860c2.34015","type":"inject","z":"12f1321f.454d1e","name":"","topic":"start","payload":"{\"brightness\": 10}","payloadType":"json","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":160,"y":2300,"wires":[["f6d71328.70e0c"]]},{"id":"24079064.98245","type":"debug","z":"12f1321f.454d1e","name":"","active":true,"tosidebar":false,"console":false,"tostatus":true,"complete":"payload","x":550,"y":2300,"wires":[]},{"id":"f6d71328.70e0c","type":"dsm","z":"12f1321f.454d1e","name":"increment","sm_config":"{\n    \"currentState\": \"stopped\",\n    \"states\": {\n        \"stopped\": {\n            \"start\": \"running\"\n        },\n        \"running\": {\n            \"run\": \"running\",\n            \"end\": \"stopped\"\n        }\n    },\n    \"data\": {\n      \"start\": true,\n      \"step\": 10\n    },\n    \"methods\": {\n        \"start\":  [\n            \"if (sm.data.start) {\",\n            \"   msg.topic = 'run';\",\n            \"   node.send(msg);\",\n            \"   node.emit('input', msg);\",\n            \"}\"\n        ],\n        \"run\": [\n            \"if (msg.payload.brightness < 100) {\",\n            \"   msg.payload.brightness = msg.payload.brightness + sm.data.step;\",\n            \"   if (msg.payload.brightness > 100) msg.payload.brightness=100;\",\n            \"   msg.topic = 'run';\",\n            \"   sm.data.start = false;\",\n            \"} else {\",\n            \"   msg.topic = 'end';\",\n            \"   sm.data.start = true;\",\n            \"}\",\n            \"timeout.interval = setTimeout(function() {\",\n            \"   if (msg.topic !== 'end') node.send(msg);\",\n            \"   node.emit('input', msg);\",\n            \"}, 1000);\"           \n        ],\n        \"onAfterTransition\": \"output=false;\",\n        \"status\": {\n            \"fill\": {\n                \"get\": \"sm.currentState === 'running' ? 'green' : 'grey'\"\n            },\n            \"shape\": \"dot\",\n            \"text\": {\n                \"get\": \"sm.currentState\"\n            }\n        }\n    }\n}","x":370,"y":2300,"wires":[["24079064.98245"]]}]
```