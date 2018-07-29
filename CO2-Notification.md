In this use case the CO2 value (e.g. from a netatmo weather station) is triggered periodically. The first `topic dsm` build a topic for the `CO2 dsm`, which only sends a notification when the high level or the low level is crossed. The `currentState` is additionally stored in the global variable `co2_level`. The status can be defined depending on the msg.payload resp. the currentState.

![dsm4-72](https://user-images.githubusercontent.com/5056710/43044093-0ada15ac-8da0-11e8-9a6f-f0be9ae2587e.png)

### Topic dsm configuration:

```
{
    "methods": {
        "onTransition": [
            "if(msg.payload.value<800) {",
            "   msg.topic='cross_low';",
            "   sta.fill='green';",
            "   output=true;",
            "} else if(msg.payload.value>1000) {",
            "   msg.topic='cross_high';",
            "   sta.fill='yellow';",
            "   output=true;",
            "} else {",
            "   msg.topic='inter';",
            "   sta.fill='grey';",
            "   output=false;",
            "}"
        ],
        "status": {
            "shape": "dot",
            "text": {
                "get": "JSON.stringify(msg.payload.value)"
            }
        }
    }
}
```

### CO2 dsm configuration:

```
{
    "globalOutput": "co2_level",
    "currentState": "low_level",
    "states": {
        "low_level": {
            "cross_high": "high_level"
        },
        "high_level": {
            "cross_low": "low_level"
        }
    },
    "methods": {
        "onTransition": [
          "msg.payload = 'co2 = '+msg.payload.value+' ppm';",
          "",
          "if (sm.currentState === 'high_level') {",
          "   sta.fill='yellow';",
          "} else if(sm.currentState === 'low_level') {",
          "   sta.fill='green';",
          "} else {",
          "sta.fill='grey';",
          "output=false;",
          "}"
          ],
        "status": {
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
[{"id":"85a8e75.de99018","type":"inject","z":"57ef434a.058a6c","name":"900","topic":"","payload":"{\"value\": 900}","payloadType":"json","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":90,"y":2800,"wires":[["3db60b40.6e1044"]]},{"id":"8bb567e2.eb33d8","type":"inject","z":"57ef434a.058a6c","name":"1050","topic":"","payload":"{\"value\": 1050}","payloadType":"json","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":90,"y":2760,"wires":[["3db60b40.6e1044"]]},{"id":"fc024b3b.4235c8","type":"debug","z":"57ef434a.058a6c","name":"","active":true,"tosidebar":true,"console":false,"tostatus":true,"complete":"payload","x":530,"y":2800,"wires":[]},{"id":"92878a5f.9c2ad8","type":"inject","z":"57ef434a.058a6c","name":"750","topic":"","payload":"{\"value\": 750}","payloadType":"json","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":90,"y":2840,"wires":[["3db60b40.6e1044"]]},{"id":"158162ae.56853d","type":"dsm","z":"57ef434a.058a6c","name":"CO2","sm_config":"{\n\t\"globalOutput\": \"co2_level\",\n\t\"currentState\": \"low_level\",\n\t\"states\": {\n\t\t\"low_level\": {\n\t\t\t\"cross_high\": \"high_level\"\n\t\t},\n\t\t\"high_level\": {\n\t\t\t\"cross_low\": \"low_level\"\n\t\t}\n\t},\n\t\"methods\": {\n\t    \"onTransition\": [\n\t        \"msg.payload = 'co2 = '+msg.payload.value+' ppm';\",\n\t        \"\",\n\t        \"if (sm.currentState === 'high_level') {\",\n\t        \"   sta.fill='yellow';\",\n\t        \"} else if(sm.currentState === 'low_level') {\",\n\t        \"   sta.fill='green';\",\n\t        \"} else {\",\n\t            \"sta.fill='grey';\",\n\t            \"output=false;\",\n\t        \"}\"\n\t    ],\n\t    \"status\": {\n            \"shape\": \"dot\",\n            \"text\": {\n                \"get\": \"sm.currentState\"\n            }\n        }\n\t}\n}","x":380,"y":2800,"wires":[["fc024b3b.4235c8"]]},{"id":"d664ab0e.73bfe8","type":"comment","z":"57ef434a.058a6c","name":"CO2 Notification _____________________________________________________________","info":"","x":320,"y":2680,"wires":[]},{"id":"3db60b40.6e1044","type":"dsm","z":"57ef434a.058a6c","name":"topic","sm_config":"{\n    \"methods\": {\n        \"onTransition\": [\n            \"if(msg.payload.value<800) {\",\n            \"   msg.topic='cross_low';\",\n            \"   sta.fill='green';\",\n            \"   output=true;\",\n            \"} else if(msg.payload.value>1000) {\",\n            \"   msg.topic='cross_high';\",\n            \"   sta.fill='yellow';\",\n            \"   output=true;\",\n            \"} else {\",\n            \"   msg.topic='inter';\",\n            \"   sta.fill='grey';\",\n            \"   output=false;\",\n            \"}\"\n        ],\n        \"status\": {\n            \"shape\": \"dot\",\n            \"text\": {\n                \"get\": \"JSON.stringify(msg.payload.value)\"\n            }\n        }\n    }\n}","x":240,"y":2800,"wires":[["158162ae.56853d"]]},{"id":"69edfb38.7e8754","type":"comment","z":"57ef434a.058a6c","name":"send a notification e.g to pushover","info":"","x":480,"y":2740,"wires":[]}]
```