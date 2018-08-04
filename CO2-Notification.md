In this use case the CO2 value (e.g. from a netatmo weather station) is triggered periodically. The status can be defined depending on the the currentState.

![co2](https://user-images.githubusercontent.com/5056710/43674022-1eb97ea0-97cd-11e8-8951-bdcc51102b21.png)

### Configuration:

```
{
    "currentState": "",
    "data": {
        "setpoint_high": 1000,
        "setpoint_low": 800,
        "greater_high": "high_level",
        "less_low":  "low_level"
    },
    "methods": {
        "onBeforeTransition": [
            "output=true;",
            "if(msg.payload.value>sm.data.setpoint_high)",
            "   sm.currentState=sm.data.greater_high;",
            "else if (msg.payload.value<sm.data.setpoint_low)",
            "   sm.currentState=sm.data.less_low;",
            "else {",
            "   sm.currentState='inter';",
            "   output=false;",
            "}"
        ],
        "onTransition": [
            "if (output) {",
            "   if (sm.currentState!==sm.old) {",
            "       sm.old=sm.currentState;",
            "   } else {",
            "       output=false;",
            "   }",
            "}"
        ],
        "onAfterTransition": [
        	"msg.topic = 'netatmo';",
	        "msg.payload = 'co2 = '+msg.payload.value+' ppm';"
        ],
        "status": {
            "fill": {
                "get": [
                    "sm.currentState===sm.data.greater_high ? 'yellow' :",
                    "sm.currentState===sm.data.less_low ? 'green' : 'grey';"
                ]
            },
            "shape": "dot",
            "text": {
                "get": "sm.currentState"
            }
        }
    }
}
```

### Flow:

```
[{"id":"85a8e75.de99018","type":"inject","z":"57ef434a.058a6c","name":"900","topic":"","payload":"{\"value\": 900}","payloadType":"json","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":90,"y":2800,"wires":[["5c0b9679.49d238"]]},{"id":"8bb567e2.eb33d8","type":"inject","z":"57ef434a.058a6c","name":"1050","topic":"","payload":"{\"value\": 1050}","payloadType":"json","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":90,"y":2760,"wires":[["5c0b9679.49d238"]]},{"id":"fc024b3b.4235c8","type":"debug","z":"57ef434a.058a6c","name":"","active":true,"tosidebar":true,"console":false,"tostatus":true,"complete":"payload","x":430,"y":2800,"wires":[]},{"id":"92878a5f.9c2ad8","type":"inject","z":"57ef434a.058a6c","name":"750","topic":"","payload":"{\"value\": 750}","payloadType":"json","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":90,"y":2840,"wires":[["5c0b9679.49d238"]]},{"id":"69edfb38.7e8754","type":"comment","z":"57ef434a.058a6c","name":"send a notification e.g to pushover","info":"","x":380,"y":2740,"wires":[]},{"id":"5c0b9679.49d238","type":"dsm","z":"57ef434a.058a6c","name":"CO2 level","sm_config":"{\n    \"currentState\": \"\",\n    \"data\": {\n        \"setpoint_high\": 1000,\n        \"setpoint_low\": 800,\n        \"greater_high\": \"high_level\",\n        \"less_low\":  \"low_level\"\n    },\n    \"methods\": {\n        \"onBeforeTransition\": [\n            \"output=true;\",\n            \"if(msg.payload.value>sm.data.setpoint_high)\",\n            \"   sm.currentState=sm.data.greater_high;\",\n            \"else if (msg.payload.value<sm.data.setpoint_low)\",\n            \"   sm.currentState=sm.data.less_low;\",\n            \"else {\",\n            \"   sm.currentState='inter';\",\n            \"   output=false;\",\n            \"}\"\n        ],\n        \"onTransition\": [\n            \"if (output) {\",\n            \"   if (sm.currentState!==sm.old) {\",\n            \"       sm.old=sm.currentState;\",\n            \"   } else {\",\n            \"       output=false;\",\n            \"   }\",\n            \"}\"\n        ],\n        \"onAfterTransition\": [\n        \t\"msg.topic = 'netatmo';\",\n\t        \"msg.payload = 'co2 = '+msg.payload.value+' ppm';\"\n        ],\n        \"status\": {\n            \"fill\": {\n                \"get\": [\n                    \"sm.currentState===sm.data.greater_high ? 'yellow' :\",\n                    \"sm.currentState===sm.data.less_low ? 'green' : 'grey';\"\n                ]\n            },\n            \"shape\": \"dot\",\n            \"text\": {\n                \"get\": \"sm.currentState\"\n            }\n        }\n    }\n}","x":270,"y":2800,"wires":[["fc024b3b.4235c8"]]}]
```