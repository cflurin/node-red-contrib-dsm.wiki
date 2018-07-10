A single node approach to store a delay (local) and to send a msg to the output after the delay.

![dsm8](https://user-images.githubusercontent.com/5056710/42512234-55f33960-8454-11e8-8857-b8e7fccedeef.jpeg)

#### Configuration
```
{
    "data": {
        "delay": 2000
    },
    "methods": {
        "set": "output=false;",
        "setDelay": "sm.data.delay = msg.payload;output=false;",
        "delay": "setTimeout(function() {node.send(msg)}, sm.data.delay);output=false;"
    }
}
```

#### Flow

```
[{"id":"4c78063a.1b1eb8","type":"comment","z":"57ef434a.058a6c","name":"Set delay, output after delay _______________________________________","info":"","x":280,"y":2800,"wires":[]},{"id":"72094f68.82658","type":"dsm","z":"57ef434a.058a6c","name":"","x":370,"y":2920,"wires":[["9f113252.681de"]]},{"id":"2682e9fc.3d7856","type":"inject","z":"57ef434a.058a6c","name":"","topic":"setDelay","payload":"3000","payloadType":"num","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":110,"y":2900,"wires":[["72094f68.82658"]]},{"id":"d81b7c.dc3a8488","type":"inject","z":"57ef434a.058a6c","name":"","topic":"setDelay","payload":"4000","payloadType":"num","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":111,"y":2938,"wires":[["72094f68.82658"]]},{"id":"9f113252.681de","type":"debug","z":"57ef434a.058a6c","name":"","active":true,"tosidebar":true,"console":false,"tostatus":true,"complete":"payload","x":590,"y":2920,"wires":[]},{"id":"4293bdd2.bc35d4","type":"inject","z":"57ef434a.058a6c","name":"set dsm","topic":"set","payload":"{\"data\":{\"delay\":2000},\"methods\":{\"set\":\"output=false;\",\"setDelay\":\"sm.data.delay = msg.payload;output=false;\",\"delay\":\"setTimeout(function() {node.send(msg)}, sm.data.delay);output=false;\"}}","payloadType":"json","repeat":"","crontab":"","once":true,"onceDelay":0.1,"x":120,"y":2860,"wires":[["72094f68.82658"]]},{"id":"b4e8039.76bb4","type":"inject","z":"57ef434a.058a6c","name":"","topic":"delay","payload":"delayed msg","payloadType":"str","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":130,"y":2980,"wires":[["72094f68.82658"]]}]
```

