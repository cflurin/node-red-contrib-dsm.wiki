This example shows the use of the general purpose method `onTransition`

![dsm10b](https://user-images.githubusercontent.com/5056710/42846723-157be758-8a1a-11e8-95b4-208a9c836038.jpeg)

### Configuration
```
{
    "currentState": "onestate",
    "states": {
        "onestate": {
            "indoor": "onestate",
            "outdoor": "onestate"
        }
    },
    "data": {
        "indoor":  20,
        "outdoor": 20
    },
    "methods": {
        "indoor": "sm.data.indoor=msg.payload",
        "outdoor": "sm.data.outdoor=msg.payload",
        "onTransition" :"if (sm.data.indoor > sm.data.outdoor) {msg.payload = 'indoor > outdoor';} else if (sm.data.indoor < sm.data.outdoor) {msg.payload = 'indoor < outdoor';} else {output = false;}"
    }
}
```

### Flow

```
[{"id":"e0e2d204.f6dd6","type":"dsm","z":"57ef434a.058a6c","name":"","sm_config":"{\n    \"currentState\": \"onestate\",\n    \"states\": {\n        \"onestate\": {\n            \"indoor\": \"onestate\",\n            \"outdoor\": \"onestate\"\n        }\n    },\n    \"data\": {\n        \"indoor\":  20,\n        \"outdoor\": 20\n    },\n    \"methods\": {\n        \"indoor\": \"sm.data.indoor=msg.payload\",\n        \"outdoor\": \"sm.data.outdoor=msg.payload\",\n        \"onTransition\" :\"if (sm.data.indoor > sm.data.outdoor) {msg.payload = 'indoor > outdoor';} else if (sm.data.indoor < sm.data.outdoor) {msg.payload = 'indoor < outdoor';} else {output = false;}\"\n    }\n}\n","x":330,"y":3940,"wires":[["4bf01ac5.4635d4"]]},{"id":"28e4441c.5361bc","type":"inject","z":"57ef434a.058a6c","name":"","topic":"indoor","payload":"22","payloadType":"num","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":100,"y":3860,"wires":[["e0e2d204.f6dd6"]]},{"id":"f52cdd49.5763c","type":"inject","z":"57ef434a.058a6c","name":"","topic":"outdoor","payload":"20","payloadType":"num","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":100,"y":4000,"wires":[["e0e2d204.f6dd6"]]},{"id":"f258d56f.351048","type":"inject","z":"57ef434a.058a6c","name":"","topic":"outdoor","payload":"25","payloadType":"num","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":100,"y":3960,"wires":[["e0e2d204.f6dd6"]]},{"id":"3db4ab7f.522f84","type":"inject","z":"57ef434a.058a6c","name":"","topic":"indoor","payload":"20","payloadType":"num","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":100,"y":3900,"wires":[["e0e2d204.f6dd6"]]},{"id":"4bf01ac5.4635d4","type":"debug","z":"57ef434a.058a6c","name":"","active":true,"tosidebar":true,"console":false,"tostatus":true,"complete":"payload","x":590,"y":3940,"wires":[]},{"id":"287fcb63.ee8314","type":"comment","z":"57ef434a.058a6c","name":"Conditional output _______________________________________","info":"","x":250,"y":3800,"wires":[]}]
```
