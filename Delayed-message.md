A single node approach to store a delay (local) and to send a msg to the output after the delay.

![delay-one-node-7 2](https://user-images.githubusercontent.com/5056710/43071094-f6b165f8-8e71-11e8-8be9-6f5767d96ac9.png)

#### Configuration
```
{
    "data": {
        "delay": 1000
    },
    "methods": {
        "setDelay": "sm.data.delay = msg.payload;output=false;",
        "delay": "setTimeout(function() {node.send(msg)}, sm.data.delay);output=false;",
        "status": {
            "fill": "blue",
            "shape": "dot",
            "text": {
                "get": "sm.data.delay"
            }
        }
    }
}
```

#### Flow

```
[{"id":"dabf0816.94bc38","type":"dsm","z":"57ef434a.058a6c","name":"","sm_config":"{\n    \"data\": {\n        \"delay\": 1000\n    },\n    \"methods\": {\n        \"setDelay\": \"sm.data.delay = msg.payload;output=false;\",\n        \"delay\": \"setTimeout(function() {node.send(msg)}, sm.data.delay);output=false;\",\n        \"status\": {\n            \"fill\": \"blue\",\n            \"shape\": \"dot\",\n            \"text\": {\n                \"get\": \"sm.data.delay\"\n            }\n        }\n    }\n}","x":310,"y":3320,"wires":[["9d6f9172.0d34d"]]},{"id":"9f673726.f46e28","type":"inject","z":"57ef434a.058a6c","name":"","topic":"setDelay","payload":"2000","payloadType":"num","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":130,"y":3300,"wires":[["dabf0816.94bc38"]]},{"id":"1222aa72.b16e86","type":"inject","z":"57ef434a.058a6c","name":"","topic":"setDelay","payload":"5000","payloadType":"num","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":131,"y":3338,"wires":[["dabf0816.94bc38"]]},{"id":"9d6f9172.0d34d","type":"debug","z":"57ef434a.058a6c","name":"","active":true,"tosidebar":true,"console":false,"tostatus":true,"complete":"payload","x":470,"y":3320,"wires":[]},{"id":"551a9f32.440ad","type":"inject","z":"57ef434a.058a6c","name":"delay","topic":"delay","payload":"delayed msg","payloadType":"str","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":150,"y":3380,"wires":[["dabf0816.94bc38"]]}]
```

