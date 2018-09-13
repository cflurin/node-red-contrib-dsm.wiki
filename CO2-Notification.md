In this use case the CO2 value (e.g. from a netatmo weather station) is triggered periodically.

![co2](https://user-images.githubusercontent.com/5056710/45492798-88d85f80-b76d-11e8-8d0a-241d1256195d.png)
### Configuration:

```
{
    "currentState": "neutral_level",
    "states": {
        "low_level": {
            "in_range": "neutral_level",
            "greater_high": "high_level"
        },
        "high_level": {
            "in_range": "neutral_level",
            "less_low": "low_level"
        },
        "neutral_level": {
            "greater_high": "high_level",
            "less_low": "low_level"
        }
    },
    "data": {
        "high": 1000,
        "low": 800
    },
    "methods": {
        "onBeforeTransition": [
            "if(msg.payload.value < sm.data.low) {",
            "   msg.topic = 'less_low';",
            "} else if(msg.payload.value > sm.data.high) {",
            "   msg.topic = 'greater_high';",
            "} else {",
            "   msg.topic = 'in_range';",
            "}"
        ],
        "in_range": [
            "sm.fill = 'yellow';",
            "output = false;"
        ],
        "greater_high": [
            "sm.fill = 'red';"
        ],
        "less_low": [
            "sm.fill = 'green';"
        ],
        "onAfterTransition": [
            "sm.text = sm.currentState+' '+msg.payload.value;",
            "msg.topic = 'netatmo';",
            "msg.payload = sm.currentState+' co2 = '+msg.payload.value+' ppm';"
        ],
        "status": {
            "fill": {
                "get": "sm.fill;"
            },
            "shape": "dot",
            "text": {
                "get": "sm.text;"
            }
        }
    }
}
```

### Flow:

```
[{"id":"85a8e75.de99018","type":"inject","z":"57ef434a.058a6c","name":"900","topic":"","payload":"{\"value\": 900}","payloadType":"json","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":90,"y":3080,"wires":[["5c0b9679.49d238"]]},{"id":"8bb567e2.eb33d8","type":"inject","z":"57ef434a.058a6c","name":"1050","topic":"","payload":"{\"value\": 1050}","payloadType":"json","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":90,"y":3000,"wires":[["5c0b9679.49d238"]]},{"id":"fc024b3b.4235c8","type":"debug","z":"57ef434a.058a6c","name":"","active":true,"tosidebar":true,"console":false,"tostatus":true,"complete":"payload","x":430,"y":3080,"wires":[]},{"id":"92878a5f.9c2ad8","type":"inject","z":"57ef434a.058a6c","name":"750","topic":"","payload":"{\"value\": 750}","payloadType":"json","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":90,"y":3120,"wires":[["5c0b9679.49d238"]]},{"id":"69edfb38.7e8754","type":"comment","z":"57ef434a.058a6c","name":"send a notification e.g to pushover","info":"","x":380,"y":3020,"wires":[]},{"id":"5c0b9679.49d238","type":"dsm","z":"57ef434a.058a6c","name":"CO2 level","sm_config":"{\n    \"currentState\": \"neutral_level\",\n    \"states\": {\n\t\t\"low_level\": {\n\t\t\t\"in_range\": \"neutral_level\",\n\t\t\t\"greater_high\": \"high_level\"\n\t\t},\n\t\t\"high_level\": {\n            \"in_range\": \"neutral_level\",\n\t\t\t\"less_low\": \"low_level\"\n\t\t},\n\t\t\"neutral_level\": {\n\t\t\t\"greater_high\": \"high_level\",\n\t\t\t\"less_low\": \"low_level\"\n\t\t}\n\t},\n    \"data\": {\n        \"high\": 1000,\n        \"low\": 800\n    },\n    \"methods\": {\n        \"onBeforeTransition\": [\n            \"if(msg.payload.value < sm.data.low) {\",\n            \"   msg.topic = 'less_low';\",\n            \"} else if(msg.payload.value > sm.data.high) {\",\n            \"   msg.topic = 'greater_high';\",\n            \"} else {\",\n            \"   msg.topic = 'in_range';\",\n            \"}\"\n        ],\n        \"in_range\": [\n            \"sm.fill = 'yellow';\",\n            \"output = false;\"\n        ],\n        \"greater_high\": [\n            \"sm.fill = 'red';\"\n        ],\n        \"less_low\": [\n            \"sm.fill = 'green';\"\n        ],\n        \"onAfterTransition\": [\n        \t\"sm.text = sm.currentState+' '+msg.payload.value;\",\n        \t\"msg.topic = 'netatmo';\",\n            \"msg.payload = sm.currentState+' co2 = '+msg.payload.value+' ppm';\"\n        ],\n        \"status\": {\n            \"fill\": {\n                \"get\": \"sm.fill;\"\n            },\n            \"shape\": \"dot\",\n            \"text\": {\n                \"get\": \"sm.text;\"\n            }\n        }\n    }\n}","x":270,"y":3080,"wires":[["fc024b3b.4235c8"]]},{"id":"e4854e5a.54c0d","type":"inject","z":"57ef434a.058a6c","name":"920","topic":"","payload":"{\"value\": 920}","payloadType":"json","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":90,"y":3040,"wires":[["5c0b9679.49d238"]]}]
```