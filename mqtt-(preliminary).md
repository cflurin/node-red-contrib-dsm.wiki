### Configuration

```
{
    "triggerInput": "trigger",
    "stateOutput": "current",
    "currentState": "disconnected",
    "states": {
        "disconnected": {
            "connect": "connected"
        },
        "connected": {
            "get_message": "disconnected"
        }
    },
    "data": {
        "options": {
            "host": "hostname",
            "port": 1883,
            "username": "...",
            "password": "..."
        }
    },
    "methods": {
        "init": [
            "sm.mqtt = require('mqtt');",
            "sta.fill = 'yellow';",
            "sta.shape = 'ring';"
        ],
        "onBeforeTransition": [
            "if (!msg.trigger) msg.trigger = 'connect';"
        ],
        "connect": [
            "var options = sm.data.options;",
            "var topic = msg.topic;",
            "sm.client = sm.mqtt.connect(options);",
            "sm.client.on('connect', function () {",
            "   sm.client.subscribe(topic, function (error) {",
            "       if (!error) {",
            "           resume('get_message', msg);",
            "       } else {",
            "           node.error(error);",
            "       }",
            "   });",
            "   sm.fill = 'green';",
            "   sm.shape = 'dot';",
            "});",
            "sm.client.on('close', function () {",
            "   resume('disconnect', msg);",
            "});",
            "sm.client.on('error', function (error) {",
            "   node.error(error);",
            "   resume('disconnect', msg);",
            "});",
            "output = false;"
        ],
        "get_message": [
            "var topic = msg.topic;",
            "sm.client.on('message', function (topic, buffer) {",
            "   msg.payload = buffer.toString();",
            "   node.send(msg);",
            "   resume('disconnect', msg);",
            "});",
            "output = false;"
        ],
        "disconnect" : [
            "sm.client.end();",
            "sm.fill = 'yellow';",
            "sm.shape = 'ring';"
        ],
        "status": {
            "fill": {
                "get": "sm.fill;"
            },
            "shape": {
                "get": "sm.shape;"
            },
            "text": {
                "get": "sm.currentState;"
            }
        }
    }
}
```