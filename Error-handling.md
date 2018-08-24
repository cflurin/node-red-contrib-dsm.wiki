Error handling using the catch node

![errorhandling](https://user-images.githubusercontent.com/5056710/44582194-10e7cc80-a7a1-11e8-80c6-6587ba26af11.png)

### Configuration

```
{
    "methods": {
            "onTransition": [
            "if (msg.payload === 0) {",
            "   sm.error = 'division by zero not allowed';",
            "   node.error(sm.error, msg);",
            "} else {",
            "   msg.payload = 100 / msg.payload;",
            "   sm.error = 'ok';",
            "   output = true;",
            "}"
        ],
        "status": {
            "fill": {
                "get": "sm.error === 'ok' ? 'green' : 'red';"
            },
            "shape": "dot",
            "text": {
                "get": "sm.error;"
            }
        }
    }
}
```

### Flow

```
[{"id":"572f4ff3.c4406","type":"catch","z":"12f1321f.454d1e","name":"","scope":["9a97a93.b162f58"],"x":90,"y":720,"wires":[["247884c5.ee8a6c"]]},{"id":"247884c5.ee8a6c","type":"debug","z":"12f1321f.454d1e","name":"","active":true,"tosidebar":true,"console":false,"tostatus":false,"complete":"true","x":260,"y":720,"wires":[]},{"id":"9a97a93.b162f58","type":"dsm","z":"12f1321f.454d1e","name":"devision","sm_config":"{\n    \"methods\": {\n            \"onTransition\": [\n            \"if (msg.payload === 0) {\",\n            \"   sm.error = 'division by zero not allowed';\",\n            \"   node.error(sm.error, msg);\",\n            \"} else {\",\n            \"   msg.payload = 100 / msg.payload;\",\n            \"   sm.error = 'ok';\",\n            \"   output = true;\",\n            \"}\"\n        ],\n        \"status\": {\n            \"fill\": {\n                \"get\": \"sm.error === 'ok' ? 'green' : 'red';\"\n            },\n            \"shape\": \"dot\",\n            \"text\": {\n                \"get\": \"sm.error;\"\n            }\n        }\n    }\n}\n","x":270,"y":620,"wires":[["75a3e752.36a2b8"]]},{"id":"b9a87614.2fd118","type":"inject","z":"12f1321f.454d1e","name":"","topic":"","payload":"10","payloadType":"num","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":90,"y":620,"wires":[["9a97a93.b162f58"]]},{"id":"75a3e752.36a2b8","type":"debug","z":"12f1321f.454d1e","name":"","active":true,"tosidebar":true,"console":false,"tostatus":false,"complete":"payload","x":450,"y":620,"wires":[]},{"id":"a2e70dca.21411","type":"inject","z":"12f1321f.454d1e","name":"","topic":"","payload":"0","payloadType":"num","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":90,"y":660,"wires":[["9a97a93.b162f58"]]}]
```