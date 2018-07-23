![timer-7 2](https://user-images.githubusercontent.com/5056710/43067950-42756b00-8e69-11e8-94f4-092649096488.png)
### Configuration:

```
{
    "data": {
        "delay1": 1000,
        "delay2": 2000
    },
    "methods": {
        "delay1": {
            "name": "setData"
        },
        "delay2": {
            "name": "setData"
        },
        "timer1": {
            "name": "timer",
            "param": "delay1"
        },
        "timer2": {
            "name": "timer",
            "param": "delay2"
        },
        "timer3": {
            "name": "timer",
            "param": 1500
        },
        "watchdog1": {
            "name": "watchdog",
            "param": 5000
        }
    }
}
```

### Flow:

```
[{"id":"72094f68.82658","type":"dsm","z":"57ef434a.058a6c","name":"timer","sm_config":"{\n    \"data\": {\n        \"delay1\": 1000,\n        \"delay2\": 2000\n    },\n    \"methods\": {\n        \"delay1\": {\n            \"name\": \"setData\"\n        },\n        \"delay2\": {\n            \"name\": \"setData\"\n        },\n        \"timer1\": {\n            \"name\": \"timer\",\n            \"param\": \"delay1\"\n        },\n        \"timer2\": {\n            \"name\": \"timer\",\n            \"param\": \"delay2\"\n        },\n        \"timer3\": {\n            \"name\": \"timer\",\n            \"param\": 1500\n        },\n        \"watchdog1\": {\n            \"name\": \"watchdog\",\n            \"param\": 5000\n        }\n    }\n}","x":360,"y":3700,"wires":[["9f113252.681de"]]},{"id":"2682e9fc.3d7856","type":"inject","z":"57ef434a.058a6c","name":"","topic":"delay1","payload":"3000","payloadType":"num","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":110,"y":3680,"wires":[["72094f68.82658"]]},{"id":"d81b7c.dc3a8488","type":"inject","z":"57ef434a.058a6c","name":"","topic":"delay2","payload":"4000","payloadType":"num","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":111,"y":3718,"wires":[["72094f68.82658"]]},{"id":"9f113252.681de","type":"debug","z":"57ef434a.058a6c","name":"","active":true,"tosidebar":true,"console":false,"tostatus":true,"complete":"payload","x":510,"y":3700,"wires":[]},{"id":"48bf8a5d.2e9584","type":"inject","z":"57ef434a.058a6c","name":"","topic":"timer1","payload":"delayed msg","payloadType":"str","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":130,"y":3760,"wires":[["72094f68.82658"]]},{"id":"d13d7f5a.ffcf7","type":"inject","z":"57ef434a.058a6c","name":"","topic":"timer2","payload":"delayed msg","payloadType":"str","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":130,"y":3800,"wires":[["72094f68.82658"]]},{"id":"f8f601f7.28bdd","type":"inject","z":"57ef434a.058a6c","name":"","topic":"timer3","payload":"delayed msg","payloadType":"str","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":130,"y":3840,"wires":[["72094f68.82658"]]},{"id":"41fee576.06d1cc","type":"inject","z":"57ef434a.058a6c","name":"","topic":"watchdog1","payload":"timeout","payloadType":"str","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":130,"y":3880,"wires":[["72094f68.82658"]]}]
``` 
