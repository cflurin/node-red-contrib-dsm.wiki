Hysteresis is often used to control a device (heating/cooling) depending on an input value (temperature).
It avoids multiple switching when the value is swinging.

For Example let's say the setpoint is 20 °C and the hysteresis is 1 °C so just set setpoint_high=20.5 and setpoint_low=19.5. The outputs `greater_high` and `less_low` can be defined as required.

![hysteresis-7 3](https://user-images.githubusercontent.com/5056710/43319232-385ca82a-91a4-11e8-8e3f-1a0efd6a7b6b.png)

### Configuration

```
{
    "currentState": "",
    "data": {
        "setpoint_high": 20.5,
        "setpoint_low": 19.5,
        "greater_high": "off",
        "less_low":  "on"
    },
    "methods": {
        "setpoint_high": {
            "name": "setData"
        },
        "setpoint_low": {
            "name": "setData"
        },
        "onTransition": [
            "if (msg.topic!=='setpoint_high' && msg.topic!=='setpoint_low') {",
            "   if(msg.payload>sm.data.setpoint_high)",
            "       sm.currentState=sm.data.greater_high;",
            "   else if (msg.payload<sm.data.setpoint_low)",
            "       sm.currentState=sm.data.less_low;",
            "   else",
            "       sm.currentState='inter';",
            "",
            "   if (sm.currentState!==sm.old) {",
            "       sm.old=sm.currentState;",
            "       if (sm.currentState==='inter')",
            "           output=false;",
            "       else",
            "           output=true;",
            "   }",
            "}",
            "else",
            "   output=false;"
            ],
        "onAfterTransition": [
            "if (sm.currentState===sm.data.greater_high)",
            "   sta.fill='blue';",
            "else if (sm.currentState===sm.data.less_low)",
            "   sta.fill='yellow';",
            "else",
            "   sta.fill='grey';",
            "",
            "msg.payload=sm.currentState;"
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

### Flow

```
[{"id":"6d37d36f.bf012c","type":"dsm","z":"cb099c1f.9ea6b","name":"hysteresis","sm_config":"{\n    \"currentState\": \"\",\n    \"data\": {\n        \"setpoint_high\": 20.5,\n        \"setpoint_low\": 19.5,\n        \"greater_high\": \"off\",\n        \"less_low\":  \"on\"\n    },\n    \"methods\": {\n        \"setpoint_high\": {\n            \"name\": \"setData\"\n        },\n        \"setpoint_low\": {\n            \"name\": \"setData\"\n        },\n        \"onTransition\": [\n            \"if (msg.topic!=='setpoint_high' && msg.topic!=='setpoint_low') {\",\n            \"   if(msg.payload>sm.data.setpoint_high)\",\n            \"       sm.currentState=sm.data.greater_high;\",\n            \"   else if (msg.payload<sm.data.setpoint_low)\",\n            \"       sm.currentState=sm.data.less_low;\",\n            \"   else\",\n            \"       sm.currentState='inter';\",\n            \"\",\n            \"   if (sm.currentState!==sm.old) {\",\n            \"       sm.old=sm.currentState;\",\n            \"       if (sm.currentState==='inter')\",\n            \"           output=false;\",\n            \"   else\",\n            \"       output=true;\",\n            \"   }\",\n            \"}\",\n            \"else\",\n            \"   output=false;\"\n            ],\n        \"onAfterTransition\": [\n            \"if (sm.currentState===sm.data.greater_high)\",\n            \"   sta.fill='blue';\",\n            \"else if (sm.currentState===sm.data.less_low)\",\n            \"   sta.fill='yellow';\",\n            \"else\",\n            \"   sta.fill='grey';\",\n            \"\",\n            \"msg.payload=sm.currentState;\"\n        ],\n        \"status\": {\n            \"shape\": \"dot\",\n            \"text\": {\n                \"get\": \"sm.currentState\"\n            }\n        }\n    }\n}","x":350,"y":4460,"wires":[["d192dee0.b4794"]]},{"id":"2c1c0a35.5a1916","type":"inject","z":"cb099c1f.9ea6b","name":"","topic":"","payload":"20","payloadType":"num","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":90,"y":4540,"wires":[["6d37d36f.bf012c"]]},{"id":"c66bfc3a.eff6e","type":"inject","z":"cb099c1f.9ea6b","name":"","topic":"","payload":"21.5","payloadType":"num","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":90,"y":4500,"wires":[["6d37d36f.bf012c"]]},{"id":"7523d449.76039c","type":"inject","z":"cb099c1f.9ea6b","name":"","topic":"","payload":"19.2","payloadType":"num","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":90,"y":4580,"wires":[["6d37d36f.bf012c"]]},{"id":"d192dee0.b4794","type":"debug","z":"cb099c1f.9ea6b","name":"","active":true,"tosidebar":true,"console":false,"tostatus":true,"complete":"payload","x":510,"y":4460,"wires":[]},{"id":"4b82e590.19df3c","type":"inject","z":"cb099c1f.9ea6b","name":"","topic":"setpoint_high","payload":"21","payloadType":"num","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":120,"y":4360,"wires":[["6d37d36f.bf012c"]]},{"id":"4b4819b2.cd4ca8","type":"inject","z":"cb099c1f.9ea6b","name":"","topic":"setpoint_low","payload":"19.5","payloadType":"num","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":120,"y":4400,"wires":[["6d37d36f.bf012c"]]},{"id":"da23046.09a25f8","type":"inject","z":"cb099c1f.9ea6b","name":"","topic":"setpoint_low","payload":"19","payloadType":"num","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":120,"y":4440,"wires":[["6d37d36f.bf012c"]]}]
```
