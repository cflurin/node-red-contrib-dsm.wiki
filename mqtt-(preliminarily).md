### Configuration

```
{
    "data": {
        "topic": "test",
        "options": {
            "host": "127.0.0.1",
            "port": 1883,
            "username": "myname",
            "password": "mypw"
        }
    },
    "methods": {
        "init": [
            "sm.mqtt = require('mqtt');"
        ],
        "onTransition": [
            "var options = sm.data.options;",
            "var topic = sm.data.topic;",
            "sm.client = sm.mqtt.connect(options);",
            "sm.client.on('connect', function () {",
            "   sm.client.subscribe(topic);",
            "   sm.fill = 'green';",
            "   sm.text = 'connected';",
            "});",
            "sm.client.on('message', function (topic, buffer) {",
            "   msg.payload = buffer.toString();",
            "   node.send(msg);",
            "   sm.client.end();",
            "});",
            "sm.client.on('close', function () {",
            "   sm.client.end();",
            "});",
            "sm.client.on('error', function (error) {",
            "   node.warn(error);",
            "   sm.client.end();",
            "});"
	],
        "status": {
            "fill": {
                "get": "sm.fill || 'grey';"
            },
            "shape": "dot",
            "text": {
                "get": "sm.text || ' ';"
            }
        }
    }
}
```