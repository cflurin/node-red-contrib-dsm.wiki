Hysteresis is often used to control a device (heating) depending on an input value (temperature).
It avoids multiple switching when the value is swinging.

For Example let's say the setpoint is 20 °C and the hysteresis is 1 °C so just set pu=20.5 and pd=19.5.

![hysteresis-7 3](https://user-images.githubusercontent.com/5056710/43314293-c8ea6484-9192-11e8-9c67-bd2cae446d5f.png)

### Configuration

```
{
    "currentState": "off",
    "data": {
        "pu": 20.5,
        "pd": 19.5
    },
    "methods": {
        "pu": {
            "name": "setData"
        },
        "pd": {
            "name": "setData"
        },
        "onTransition": [
            "if (msg.topic!=='pu' && msg.topic!=='pd') {",
            "   if(msg.payload>sm.data.pu) sm.currentState='off';",
            "   else if (msg.payload<sm.data.pd) sm.currentState='on';",
            "   else sm.currentState='inter';",
            "",
            "   if (sm.currentState!==sm.old) {",
            "       sm.old=sm.currentState;",
            "       if (sm.currentState==='inter') output=false;",
            "       else output=true;",
            "   }",
            "}",
            "else output=false;"
            ],
        "onAfterTransition": [
            "if (sm.currentState==='off') sta.fill='blue';",
            "else if (sm.currentState==='on') sta.fill='yellow';",
            "else sta.fill='grey';",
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
[{"id":"6d37d36f.bf012c","type":"dsm","z":"cb099c1f.9ea6b","name":"hysteresis","sm_config":"{\n    \"currentState\": \"off\",\n    \"data\": {\n        \"pu\": 20.5,\n        \"pd\": 19.5\n    },\n    \"methods\": {\n        \"pu\": {\n            \"name\": \"setData\"\n        },\n        \"pd\": {\n            \"name\": \"setData\"\n        },\n        \"onTransition\": [\n            \"if (msg.topic!=='pu' && msg.topic!=='pd') {\",\n            \"   if(msg.payload>sm.data.pu) sm.currentState='off';\",\n            \"   else if (msg.payload<sm.data.pd) sm.currentState='on';\",\n            \"   else sm.currentState='inter';\",\n            \"\",\n            \"   if (sm.currentState!==sm.old) {\",\n            \"       sm.old=sm.currentState;\",\n            \"       if (sm.currentState==='inter') output=false;\",\n            \"       else output=true;\",\n            \"   }\",\n            \"}\",\n            \"else output=false;\"\n            ],\n        \"onAfterTransition\": [\n            \"if (sm.currentState==='off') sta.fill='blue';\",\n            \"else if (sm.currentState==='on') sta.fill='yellow';\",\n            \"else sta.fill='grey';\",\n            \"\",\n            \"msg.payload=sm.currentState;\"\n        ],\n        \"status\": {\n            \"shape\": \"dot\",\n            \"text\": {\n                \"get\": \"sm.currentState\"\n            }\n        }\n    }\n}","x":290,"y":4420,"wires":[["d192dee0.b4794"]]},{"id":"2c1c0a35.5a1916","type":"inject","z":"cb099c1f.9ea6b","name":"","topic":"","payload":"20","payloadType":"num","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":110,"y":4500,"wires":[["6d37d36f.bf012c"]]},{"id":"c66bfc3a.eff6e","type":"inject","z":"cb099c1f.9ea6b","name":"","topic":"","payload":"21.5","payloadType":"num","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":110,"y":4460,"wires":[["6d37d36f.bf012c"]]},{"id":"7523d449.76039c","type":"inject","z":"cb099c1f.9ea6b","name":"","topic":"","payload":"19.2","payloadType":"num","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":110,"y":4540,"wires":[["6d37d36f.bf012c"]]},{"id":"d192dee0.b4794","type":"debug","z":"cb099c1f.9ea6b","name":"","active":true,"tosidebar":true,"console":false,"tostatus":true,"complete":"payload","x":450,"y":4420,"wires":[]},{"id":"4b82e590.19df3c","type":"inject","z":"cb099c1f.9ea6b","name":"","topic":"pu","payload":"21","payloadType":"num","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":110,"y":4340,"wires":[["6d37d36f.bf012c"]]},{"id":"4b4819b2.cd4ca8","type":"inject","z":"cb099c1f.9ea6b","name":"","topic":"pd","payload":"19.5","payloadType":"num","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":110,"y":4380,"wires":[["6d37d36f.bf012c"]]},{"id":"da23046.09a25f8","type":"inject","z":"cb099c1f.9ea6b","name":"","topic":"pd","payload":"19","payloadType":"num","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":110,"y":4420,"wires":[["6d37d36f.bf012c"]]}]
```
