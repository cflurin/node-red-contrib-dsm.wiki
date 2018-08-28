Features:

- Start/Stop
- The interval can be set without redeploying

![interval](https://user-images.githubusercontent.com/5056710/44735525-10c33600-aaed-11e8-8f0f-316fafa4473d.png)

### Configuration

```
{
    "stateOutput": "state",
    "currentState": "stopped",
    "states": {
        "stopped": {
            "start": "running"
        },
        "running": {
            "run": "running",
            "stop": "stopped"
        }
    },
    "data": {
        "ready": true,
        "interval": 2000
    },
    "methods": {
        "interval": {
            "name": "setData"
        },
        "start":  [
            "if (sm.data.ready) {",
            "   sm.data.ready = false;",
            "   msg.topic = 'run';",
            "   node.send(msg);",
            "   node.emit('input', msg);",
            "}"
        ],
        "run": [
            "if (sm.currentState === 'running') {",
            "   sm.timer = setTimeout(function() {",
            "       node.send(msg);",
            "       node.emit('input', msg);",
            "   }, sm.data.interval);",
            "}"
        ],
        "stop": [
            "sm.data.ready = true;",
            "if (sm.timer) {",
            "   clearTimeout(sm.timer);",
            "}"
        ],
        "onAfterTransition": "output = false;",
        "status": {
            "fill": {
                "get": "sm.currentState === 'running' ? 'green' : 'grey'"
            },
            "shape": "dot",
            "text": {
                "get": "sm.currentState === 'running' ? 'interval ' + sm.data.interval : sm.currentState"
            }
        }
    }
}
```

### Flow

```
[{"id":"f24fc42e.4e66f8","type":"inject","z":"12f1321f.454d1e","name":"","topic":"start","payload":"my payload","payloadType":"str","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":120,"y":2640,"wires":[["d778099a.5e4988"]]},{"id":"92d37192.ca9dc","type":"debug","z":"12f1321f.454d1e","name":"","active":true,"tosidebar":true,"console":false,"tostatus":false,"complete":"payload","x":470,"y":2640,"wires":[]},{"id":"d778099a.5e4988","type":"dsm","z":"12f1321f.454d1e","name":"interval","sm_config":"{\n    \"stateOutput\": \"state\",\n    \"currentState\": \"stopped\",\n    \"states\": {\n        \"stopped\": {\n            \"start\": \"running\"\n        },\n        \"running\": {\n            \"run\": \"running\",\n            \"stop\": \"stopped\"\n        }\n    },\n    \"data\": {\n        \"ready\": true,\n        \"interval\": 2000\n    },\n    \"methods\": {\n        \"interval\": {\n            \"name\": \"setData\"\n        },\n        \"start\":  [\n            \"if (sm.data.ready) {\",\n            \"   sm.data.ready = false;\",\n            \"   msg.topic = 'run';\",\n            \"   node.send(msg);\",\n            \"   node.emit('input', msg);\",\n            \"}\"\n        ],\n        \"run\": [\n            \"if (sm.currentState === 'running') {\",\n            \"   sm.timer = setTimeout(function() {\",\n            \"       node.send(msg);\",\n            \"       node.emit('input', msg);\",\n            \"   }, sm.data.interval);\",\n            \"}\"\n        ],\n        \"stop\": [\n            \"sm.data.ready = true;\",\n            \"if (sm.timer) {\",\n            \"   clearTimeout(sm.timer);\",\n            \"}\"\n        ],\n        \"onAfterTransition\": \"output = false;\",\n        \"status\": {\n            \"fill\": {\n                \"get\": \"sm.currentState === 'running' ? 'green' : 'grey'\"\n            },\n            \"shape\": \"dot\",\n            \"text\": {\n                \"get\": \"sm.currentState === 'running' ? 'interval ' + sm.data.interval : sm.currentState\"\n            }\n        }\n    }\n}","x":320,"y":2640,"wires":[["92d37192.ca9dc"]]},{"id":"8a912ca9.9cdf6","type":"inject","z":"12f1321f.454d1e","name":"","topic":"stop","payload":"stopped","payloadType":"str","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":110,"y":2700,"wires":[["d778099a.5e4988"]]},{"id":"77f73c92.73d814","type":"inject","z":"12f1321f.454d1e","name":"","topic":"interval","payload":"3000","payloadType":"num","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":110,"y":2580,"wires":[["d778099a.5e4988"]]},{"id":"2a22c043.38f95","type":"inject","z":"12f1321f.454d1e","name":"","topic":"interval","payload":"1000","payloadType":"num","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":110,"y":2540,"wires":[["d778099a.5e4988"]]}]
```