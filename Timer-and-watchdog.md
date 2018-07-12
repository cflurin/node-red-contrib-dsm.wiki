![dsm9](https://user-images.githubusercontent.com/5056710/42625516-3c217dd8-85c8-11e8-8db2-9a9553218e98.jpeg)

### Configuration:

```
{
    "data": {
        "delay1": 1000,
        "delay2": 2000
    },
    "methods": {
        "set": "output=false;",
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
[{"id":"4c78063a.1b1eb8","type":"comment","z":"57ef434a.058a6c","name":"timer and watchdog _______________________________________","info":"","x":250,"y":2800,"wires":[]},{"id":"72094f68.82658","type":"dsm","z":"57ef434a.058a6c","name":"","x":410,"y":2920,"wires":[["9f113252.681de"]]},{"id":"2682e9fc.3d7856","type":"inject","z":"57ef434a.058a6c","name":"","topic":"delay1","payload":"3000","payloadType":"num","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":110,"y":2900,"wires":[["72094f68.82658"]]},{"id":"d81b7c.dc3a8488","type":"inject","z":"57ef434a.058a6c","name":"","topic":"delay2","payload":"4000","payloadType":"num","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":111,"y":2938,"wires":[["72094f68.82658"]]},{"id":"9f113252.681de","type":"debug","z":"57ef434a.058a6c","name":"","active":true,"tosidebar":true,"console":false,"tostatus":true,"complete":"payload","x":650,"y":2920,"wires":[]},{"id":"4293bdd2.bc35d4","type":"inject","z":"57ef434a.058a6c","name":"set dsm","topic":"set","payload":"{\"data\":{\"delay1\":1000,\"delay2\":2000},\"methods\":{\"set\":\"output=false;\",\"delay1\":{\"name\":\"setData\"},\"delay2\":{\"name\":\"setData\"},\"timer1\":{\"name\":\"timer\",\"param\":\"delay1\"},\"timer2\":{\"name\":\"timer\",\"param\":\"delay2\"},\"timer3\":{\"name\":\"timer\",\"param\":1500},\"watchdog1\":{\"name\":\"watchdog\",\"param\":5000}}}","payloadType":"json","repeat":"","crontab":"","once":true,"onceDelay":0.1,"x":340,"y":2860,"wires":[["72094f68.82658"]]},{"id":"48bf8a5d.2e9584","type":"inject","z":"57ef434a.058a6c","name":"","topic":"timer1","payload":"delayed msg","payloadType":"str","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":130,"y":2980,"wires":[["72094f68.82658"]]},{"id":"d13d7f5a.ffcf7","type":"inject","z":"57ef434a.058a6c","name":"","topic":"timer2","payload":"delayed msg","payloadType":"str","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":130,"y":3020,"wires":[["72094f68.82658"]]},{"id":"f8f601f7.28bdd","type":"inject","z":"57ef434a.058a6c","name":"","topic":"timer3","payload":"delayed msg","payloadType":"str","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":130,"y":3060,"wires":[["72094f68.82658"]]},{"id":"41fee576.06d1cc","type":"inject","z":"57ef434a.058a6c","name":"","topic":"watchdog1","payload":"timeout","payloadType":"str","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":130,"y":3100,"wires":[["72094f68.82658"]]}]
``` 
