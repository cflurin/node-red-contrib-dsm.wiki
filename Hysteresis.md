Hysteresis is often used to control a device (heating) depending on an input value (temperature).
It avoids multiple switching when the value is swinging.

For Example let's say the setpoint is 20 °C degrees and the hysteresis is 1 °C so just set pu=20.5 and pd=19.5.

![hysteresis-7 2](https://user-images.githubusercontent.com/5056710/43150076-519097a8-8f69-11e8-85cc-3e5784ed9515.png)

### Configuration

```
{
    "currentState": "off",
    "data": {
        "pu": 20.5,
        "pd": 19.5,
        "old": " "
    },
    "methods": {
        "onBeforeTransition": "if(msg.payload>sm.data.pu){sm.currentState='off';}else if(msg.payload<sm.data.pd){sm.currentState='on';}else{sm.currentState='inter';}",
        "onTransition": "if(sm.currentState!==sm.data.old){sm.data.old=sm.currentState;if(sm.currentState==='inter'){output=false;}else{output=true;}}else{output=false;}",
        "onAfterTransition": "if(sm.currentState==='off'){sta.fill='blue';}else if(sm.currentState==='on'){sta.fill='yellow';}else{sta.fill='grey';};msg.payload=sm.currentState;",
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
[{"id":"6d37d36f.bf012c","type":"dsm","z":"cb099c1f.9ea6b","name":"hysteresis","sm_config":"{\n    \"currentState\": \"off\",\n    \"data\": {\n        \"pu\": 20.5,\n        \"pd\": 19.5,\n        \"old\": \" \"\n    },\n    \"methods\": {\n        \"onBeforeTransition\": \"if(msg.payload>sm.data.pu){sm.currentState='off';}else if(msg.payload<sm.data.pd){sm.currentState='on';}else{sm.currentState='inter';}\",\n        \"onTransition\": \"if(sm.currentState!==sm.data.old){sm.data.old=sm.currentState;if(sm.currentState==='inter'){output=false;}else{output=true;}}else{output=false;}\",\n        \"onAfterTransition\": \"if(sm.currentState==='off'){sta.fill='blue';}else if(sm.currentState==='on'){sta.fill='yellow';}else{sta.fill='grey';};msg.payload=sm.currentState;\",\n        \"status\": {\n            \"shape\": \"dot\",\n            \"text\": {\n                \"get\": \"sm.currentState\"\n            }\n        }\n    }\n}\n","x":270,"y":4380,"wires":[["d192dee0.b4794"]]},{"id":"2c1c0a35.5a1916","type":"inject","z":"cb099c1f.9ea6b","name":"","topic":"","payload":"20","payloadType":"num","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":110,"y":4380,"wires":[["6d37d36f.bf012c"]]},{"id":"c66bfc3a.eff6e","type":"inject","z":"cb099c1f.9ea6b","name":"","topic":"","payload":"21.5","payloadType":"num","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":110,"y":4340,"wires":[["6d37d36f.bf012c"]]},{"id":"7523d449.76039c","type":"inject","z":"cb099c1f.9ea6b","name":"","topic":"","payload":"18.8","payloadType":"num","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":110,"y":4420,"wires":[["6d37d36f.bf012c"]]},{"id":"d192dee0.b4794","type":"debug","z":"cb099c1f.9ea6b","name":"","active":true,"tosidebar":true,"console":false,"tostatus":true,"complete":"payload","x":430,"y":4380,"wires":[]}]
```
