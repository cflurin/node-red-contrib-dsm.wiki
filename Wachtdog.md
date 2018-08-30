The delay (time after a message is sent to the output) is stored in a global variable. The delay can be generally used for several watchdogs and is persistent. Use contextStorage to save the global context.

![watchdog](https://user-images.githubusercontent.com/5056710/44849481-8c8ec100-ac5a-11e8-9a40-6bcce2740dc2.png)

### Configuration

```
{
    "data": {
        "delay": 0
    },
    "methods": {
        "onBeforeTransition": [
            "sm.data.delay = global.get('delay') || 0;"
        ],
        "setDelay": [
            "global.set('delay', msg.payload);",
            "sm.data.delay = msg.payload;"
        ],
        "watchdog": {
            "name": "watchdog",
            "param": "delay"
        },
        "status": {
            "fill": "blue",
            "shape": "dot",
            "text": {
                "get": "msg.topic + ' ' + sm.data.delay"
            }
        }
    }
}
```

### Flow

```
[{"id":"4bf696f7.d2bea8","type":"inject","z":"895bbff8.0e6c4","name":"watchdog","topic":"watchdog","payload":"timeout","payloadType":"str","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":140,"y":4040,"wires":[["cda8bd6.9d20a4"]]},{"id":"3faabf63.f7aa9","type":"debug","z":"895bbff8.0e6c4","name":"","active":true,"tosidebar":true,"console":false,"tostatus":true,"complete":"payload","x":470,"y":4000,"wires":[]},{"id":"cda8bd6.9d20a4","type":"dsm","z":"895bbff8.0e6c4","name":"watchdog","sm_config":"{\n    \"data\": {\n        \"delay\": 0\n    },\n    \"methods\": {\n        \"onBeforeTransition\": [\n            \"sm.data.delay = global.get('delay') || 0;\"\n        ],\n        \"setDelay\": [\n            \"global.set('delay', msg.payload);\",\n            \"sm.data.delay = msg.payload;\"\n        ],\n        \"watchdog\": {\n            \"name\": \"watchdog\",\n            \"param\": \"delay\"\n        },\n        \"status\": {\n            \"fill\": \"blue\",\n            \"shape\": \"dot\",\n            \"text\": {\n                \"get\": \"msg.topic + ' ' + sm.data.delay\"\n            }\n        }\n    }\n}","x":310,"y":4000,"wires":[["3faabf63.f7aa9"]]},{"id":"9d0536ab.f747a8","type":"inject","z":"895bbff8.0e6c4","name":"","topic":"setDelay","payload":"1000","payloadType":"num","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":130,"y":4000,"wires":[["cda8bd6.9d20a4"]]},{"id":"194d0d5c.c80d93","type":"inject","z":"895bbff8.0e6c4","name":"","topic":"setDelay","payload":"5000","payloadType":"num","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":130,"y":3960,"wires":[["cda8bd6.9d20a4"]]}]
```