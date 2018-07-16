This example shows the use of the general purpose method `onTransition`

![dsm10](https://user-images.githubusercontent.com/5056710/42775899-d81a9d58-8935-11e8-8f1c-08ae08dd994a.jpeg)

### Configuration
```
{
    "stateOutput": "payload",
    "data": {
        "indoor":  20,
        "outdoor": 20
    },
    "methods": {
        "indoor": "sm.data.indoor=msg.payload",
        "outdoor": "sm.data.outdoor=msg.payload",
        "onTransition" :"if (sm.data.indoor > sm.data.outdoor) {msg.payload = 'indoor>outdoor';} else if (sm.data.indoor < sm.data.outdoor) {msg.payload = 'indoor < outdoor';} else {output = false;}"
    }
}
```

### Flow

```
[{"id":"597f1fbd.5d1c8","type":"dsm","z":"cb099c1f.9ea6b","name":"","sm_config":"{\n    \"stateOutput\": \"payload\",\n    \"data\": {\n        \"indoor\":  20,\n        \"outdoor\": 20\n    },\n    \"methods\": {\n        \"indoor\": \"sm.data.indoor=msg.payload\",\n        \"outdoor\": \"sm.data.outdoor=msg.payload\",\n        \"onTransition\" :\"if (sm.data.indoor > sm.data.outdoor) {msg.payload = 'indoor > outdoor';} else if (sm.data.indoor < sm.data.outdoor) {msg.payload = 'indoor < outdoor';} else {output = false;}\"\n    }\n}\n","x":350,"y":1760,"wires":[["a6ba79f7.8a8098"]]},{"id":"8a390cdb.85c87","type":"inject","z":"cb099c1f.9ea6b","name":"","topic":"indoor","payload":"22","payloadType":"num","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":120,"y":1680,"wires":[["597f1fbd.5d1c8"]]},{"id":"70126f83.1524b","type":"inject","z":"cb099c1f.9ea6b","name":"","topic":"outdoor","payload":"20","payloadType":"num","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":120,"y":1820,"wires":[["597f1fbd.5d1c8"]]},{"id":"f6f4d422.caaa08","type":"inject","z":"cb099c1f.9ea6b","name":"","topic":"outdoor","payload":"25","payloadType":"num","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":120,"y":1780,"wires":[["597f1fbd.5d1c8"]]},{"id":"31d9bf69.4cb14","type":"inject","z":"cb099c1f.9ea6b","name":"","topic":"indoor","payload":"20","payloadType":"num","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":120,"y":1720,"wires":[["597f1fbd.5d1c8"]]},{"id":"a6ba79f7.8a8098","type":"debug","z":"cb099c1f.9ea6b","name":"","active":true,"tosidebar":true,"console":false,"tostatus":true,"complete":"payload","x":590,"y":1760,"wires":[]},{"id":"cab6a5a4.76b788","type":"comment","z":"cb099c1f.9ea6b","name":"Conditional output _______________________________________","info":"","x":270,"y":1620,"wires":[]}]
```

