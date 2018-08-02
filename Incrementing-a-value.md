Incrementing a value can be used e.g. to turn on a light incrementing the brightness from 0 to 100 by a step of 10.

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
            "running": "running",
            "end": "stopped"
        }
    },
    "data": {
      "step": 10
    },
    "methods": {
        "onBeforeTransition": [
            "if (msg.payload.brightness < 100) {",
            "   msg.payload.brightness = msg.payload.brightness + sm.data.step;",
            "   if (msg.payload.brightness > 100) msg.payload.brightness=100;",
            "   msg.topic = 'running';sm.currentState = 'running';",
            "} else {",
            "   msg.topic = 'end';",
            "   sm.currentState = 'stopped';",
            "}"
        ],
        "running": [
            "sm.timer = setTimeout(function() {",
            "   node.send(msg);",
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
[{"id":"f6d71328.70e0c","type":"dsm","z":"12f1321f.454d1e","name":"increment","sm_config":"{\n    \"currentState\": \"stopped\",\n    \"states\": {\n        \"stopped\": {\n            \"start\": \"running\"\n        },\n        \"running\": {\n            \"running\": \"running\",\n            \"end\": \"stopped\"\n        }\n    },\n    \"data\": {\n      \"step\": 10\n    },\n    \"methods\": {\n        \"onBeforeTransition\": [\n            \"if (msg.payload.brightness < 100) {\",\n            \"   msg.payload.brightness = msg.payload.brightness + sm.data.step;\",\n            \"   if (msg.payload.brightness > 100) msg.payload.brightness=100;\",\n            \"   msg.topic = 'running';sm.currentState = 'running';\",\n            \"} else {\",\n            \"   msg.topic = 'end';\",\n            \"   sm.currentState = 'stopped';\",\n            \"}\"\n        ],\n        \"running\": [\n            \"sm.timer = setTimeout(function() {\",\n            \"   node.send(msg);\",\n            \"   node.emit('input', msg);\",\n            \"}, 1000);\"           \n        ],\n        \"onAfterTransition\": \"output=false;\",\n        \"status\": {\n            \"fill\": {\n                \"get\": \"sm.currentState === 'running' ? 'green' : 'grey'\"\n            },\n            \"shape\": \"dot\",\n            \"text\": {\n                \"get\": \"sm.currentState\"\n            }\n        }\n    }\n}\n\n\n","x":330,"y":1880,"wires":[["24079064.98245"]]},{"id":"a4a860c2.34015","type":"inject","z":"12f1321f.454d1e","name":"","topic":"start","payload":"{\"brightness\": 0}","payloadType":"json","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":140,"y":1880,"wires":[["f6d71328.70e0c"]]},{"id":"24079064.98245","type":"debug","z":"12f1321f.454d1e","name":"","active":true,"tosidebar":false,"console":false,"tostatus":true,"complete":"payload","x":490,"y":1880,"wires":[]}]
```