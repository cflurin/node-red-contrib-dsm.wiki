Purpose: brightness fade-in and fade-out

Settings:

- step: increasing/decreasing value
- delay: time interval in milliseconds between steps

**Note: version 0.10.1 or higher required.**

![fading](https://user-images.githubusercontent.com/5056710/44943477-325f3e80-adc7-11e8-8a53-e2babac6b1fd.png)

### Configuration

```
{
    "currentState": "stopped",
    "states": {
        "stopped": {
            "fade-in": "increasing",
            "fade-out": "decreasing"
        },
        "increasing": {
            "increasing": "increasing",
            "fade-out": "decreasing",
            "end": "stopped"
        },
        "decreasing": {
            "decreasing": "decreasing",
            "fade-in": "increasing",
            "end": "stopped"
        }
    },
    "data": {
      "brightness": 0,
      "target": 0,
      "step": 5,
      "delay": 1000
    },
    "methods": {
        "target": [
            "sm.data.target = msg.payload;",
            "msg.payload = sm.data.brightness;",
            "if (sm.data.target >= sm.data.brightness) {",
            "   sm.currentState = 'increasing';",
            "   msg.topic = 'increasing';",
            "} else if (sm.data.target < sm.data.brightness) {",
            "   sm.currentState = 'decreasing';",
            "   msg.topic = 'decreasing';",
            "}",
            "if (timeout.interval) {",
            "   clearTimeout(timeout.interval);",
            "}",
            "node.emit('input', msg);"
        ],
        "increasing": [
            "if (msg.payload < sm.data.target) {",
            "   msg.payload = msg.payload + sm.data.step;",
            "   if (msg.payload > sm.data.target) msg.payload = sm.data.target;",
            "   sm.data.brightness = msg.payload;",
            "   timeout.interval = setTimeout(function() {",
            "       node.send(msg);",
            "       node.emit('input', msg);",
            "   }, sm.data.delay);",
            "} else {",
            "   sm.currentState = 'stopped';",
            "}"
        ],
        "decreasing": [
            "if (msg.payload > sm.data.target) {",
            "   msg.payload = msg.payload - sm.data.step;",
            "   if (msg.payload < sm.data.target) msg.payload = sm.data.target;",
            "   sm.data.brightness = msg.payload;",
            "   timeout.interval = setTimeout(function() {",
            "       node.send(msg);",
            "       node.emit('input', msg);",
            "   }, sm.data.delay);",
            "} else {",
            "   sm.currentState = 'stopped';",
            "}"
        ],
        "onAfterTransition": "output = false;",
        "status": {
            "fill": {
                "get": "sm.currentState==='increasing'?'yellow':sm.currentState==='decreasing'?'blue':'grey'"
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
[{"id":"c5c110d2.4094a","type":"inject","z":"12f1321f.454d1e","name":"","topic":"target","payload":"0","payloadType":"num","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":110,"y":2700,"wires":[["b627f828.207308"]]},{"id":"2773e39b.3de92c","type":"debug","z":"12f1321f.454d1e","name":"","active":true,"tosidebar":false,"console":false,"tostatus":true,"complete":"payload","x":470,"y":2700,"wires":[]},{"id":"b627f828.207308","type":"dsm","z":"12f1321f.454d1e","name":"fading","sm_config":"{\n    \"currentState\": \"stopped\",\n    \"states\": {\n        \"stopped\": {\n            \"fade-in\": \"increasing\",\n            \"fade-out\": \"decreasing\"\n        },\n        \"increasing\": {\n            \"increasing\": \"increasing\",\n            \"fade-out\": \"decreasing\",\n            \"end\": \"stopped\"\n        },\n        \"decreasing\": {\n            \"decreasing\": \"decreasing\",\n            \"fade-in\": \"increasing\",\n            \"end\": \"stopped\"\n        }\n    },\n    \"data\": {\n      \"brightness\": 0,\n      \"target\": 0,\n      \"step\": 5,\n      \"delay\": 1000\n    },\n    \"methods\": {\n        \"target\": [\n            \"sm.data.target = msg.payload;\",\n            \"msg.payload = sm.data.brightness;\",\n            \"if (sm.data.target >= sm.data.brightness) {\",\n            \"   sm.currentState = 'increasing';\",\n            \"   msg.topic = 'increasing';\",\n            \"} else if (sm.data.target < sm.data.brightness) {\",\n            \"   sm.currentState = 'decreasing';\",\n            \"   msg.topic = 'decreasing';\",\n            \"}\",\n            \"if (timeout.interval) {\",\n            \"   clearTimeout(timeout.interval);\",\n            \"}\",\n            \"node.emit('input', msg);\"\n        ],\n        \"increasing\": [\n            \"if (msg.payload < sm.data.target) {\",\n            \"   msg.payload = msg.payload + sm.data.step;\",\n            \"   if (msg.payload > sm.data.target) msg.payload = sm.data.target;\",\n            \"   sm.data.brightness = msg.payload;\",\n            \"   timeout.interval = setTimeout(function() {\",\n            \"       node.send(msg);\",\n            \"       node.emit('input', msg);\",\n            \"   }, sm.data.delay);\",\n            \"} else {\",\n            \"   sm.currentState = 'stopped';\",\n            \"}\"\n        ],\n        \"decreasing\": [\n            \"if (msg.payload > sm.data.target) {\",\n            \"   msg.payload = msg.payload - sm.data.step;\",\n            \"   if (msg.payload < sm.data.target) msg.payload = sm.data.target;\",\n            \"   sm.data.brightness = msg.payload;\",\n            \"   timeout.interval = setTimeout(function() {\",\n            \"       node.send(msg);\",\n            \"       node.emit('input', msg);\",\n            \"   }, sm.data.delay);\",\n            \"} else {\",\n            \"   sm.currentState = 'stopped';\",\n            \"}\"\n        ],\n        \"onAfterTransition\": \"output = false;\",\n        \"status\": {\n            \"fill\": {\n                \"get\": \"sm.currentState==='increasing'?'yellow':sm.currentState==='decreasing'?'blue':'grey'\"\n            },\n            \"shape\": \"dot\",\n            \"text\": {\n                \"get\": \"sm.currentState\"\n            }\n        }\n    }\n}","x":320,"y":2700,"wires":[["2773e39b.3de92c"]]},{"id":"a1592fd2.4fbfb","type":"inject","z":"12f1321f.454d1e","name":"","topic":"target","payload":"50","payloadType":"num","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":120,"y":2740,"wires":[["b627f828.207308"]]},{"id":"c529a5ce.f88ea8","type":"inject","z":"12f1321f.454d1e","name":"","topic":"target","payload":"80","payloadType":"num","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":120,"y":2780,"wires":[["b627f828.207308"]]},{"id":"882fcf6c.1d325","type":"ui_slider","z":"12f1321f.454d1e","name":"brightness","label":"{{ value }}","group":"5473257d.b9e0cc","order":1,"width":0,"height":0,"passthru":true,"topic":"target","min":0,"max":"100","step":"5","x":110,"y":2640,"wires":[["383e5d0a.f35d82"]]},{"id":"383e5d0a.f35d82","type":"dsm","z":"12f1321f.454d1e","name":"filter","sm_config":"{\n    \"methods\": {\n        \"onTransition\": {\n            \"name\": \"watchdog\",\n            \"param\": 1000,\n            \"do\": \"node.status({}); node.send(msg);\"\n        },\n        \"status\": {\n            \"fill\": \"blue\",\n            \"shape\": \"dot\",\n            \"text\": {\n                \"get\": \"msg.payload\"\n            }\n        }\n    }\n}","x":310,"y":2640,"wires":[["b627f828.207308"]]},{"id":"5473257d.b9e0cc","type":"ui_group","z":"","name":"Fading","tab":"b3919092.51f7","disp":true,"width":"6","collapse":false},{"id":"b3919092.51f7","type":"ui_tab","z":"","name":"Light","icon":"dashboard","order":3}]
```
