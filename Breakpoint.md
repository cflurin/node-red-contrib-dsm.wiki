![breakpoint](https://user-images.githubusercontent.com/5056710/44028091-0f769328-9ef9-11e8-90f0-23f7514ffb4e.png)

### Configuration

```
{
    "data": {
        "warn": false,
        "breakpoint": false
    },
	"methods": {
        "warn": "sm.data.warn = !sm.data.warn;",
        "breakpoint": "sm.data.breakpoint = !sm.data.breakpoint;",
        "onTransition": [
            "if (msg.topic !== 'warn' && msg.topic !== 'breakpoint') {",
            "   if (sm.data.warn) node.warn(msg.payload);",
            "   if (sm.data.breakpoint) output = sm.data.breakpoint;",
            "}"
        ],
        "status": {
            "fill": {
                "get": "sm.data.warn || sm.data.breakpoint ? 'yellow' : 'grey';"
            },
            "shape": "dot",
            "text": {
                "get": "'warn: '+sm.data.warn+' - breakpoint: '+sm.data.breakpoint;"
            }
        }
    }
}
```

### Flow

```
[{"id":"7991b176.eb117","type":"dsm","z":"895bbff8.0e6c4","name":"dsm","sm_config":"{\n    \"data\": {\n        \"warn\": false,\n        \"breakpoint\": false\n    },\n\t\"methods\": {\n        \"warn\": \"sm.data.warn = !sm.data.warn;\",\n        \"breakpoint\": \"sm.data.breakpoint = !sm.data.breakpoint;\",\n\t    \"onTransition\": [\n\t        \"if (msg.topic !== 'warn' && msg.topic !== 'breakpoint') {\",\n            \"   if (sm.data.warn) node.warn(msg.payload);\",\n            \"   if (sm.data.breakpoint) output = sm.data.breakpoint;\",\n            \"}\"\n        ],\n\t    \"status\": {\n\t        \"fill\": {\n                \"get\": \"sm.data.warn || sm.data.breakpoint ? 'yellow' : 'grey';\"\n            },\n            \"shape\": \"dot\",\n            \"text\": {\n                \"get\": \"'warn: '+sm.data.warn+' - breakpoint: '+sm.data.breakpoint;\"\n            }\n        }\n\t}\n}","x":370,"y":2760,"wires":[["185f30c1.92631f"]]},{"id":"2a792da2.d89ce2","type":"inject","z":"895bbff8.0e6c4","name":"","topic":"","payload":"show me","payloadType":"str","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":160,"y":2760,"wires":[["7991b176.eb117"]]},{"id":"72efc801.8e68d8","type":"inject","z":"895bbff8.0e6c4","name":"","topic":"warn","payload":"toggle","payloadType":"str","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":170,"y":2720,"wires":[["7991b176.eb117"]]},{"id":"3fd4fb84.53cf64","type":"inject","z":"895bbff8.0e6c4","name":"","topic":"breakpoint","payload":"toggle","payloadType":"str","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":180,"y":2680,"wires":[["7991b176.eb117"]]},{"id":"185f30c1.92631f","type":"debug","z":"895bbff8.0e6c4","name":"","active":true,"tosidebar":true,"console":false,"tostatus":false,"complete":"payload","x":510,"y":2760,"wires":[]}]
```