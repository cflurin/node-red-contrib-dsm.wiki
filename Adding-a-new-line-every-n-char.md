![dsm7](https://user-images.githubusercontent.com/5056710/42457022-9bf5df4e-8396-11e8-9d99-9ed8f22b6024.jpeg)

#### Configuration
```
{
    "methods": {
        "set": "output=false;",
        "addLinefeed": "msg.payload = msg.payload.replace(/(.{3})/g,'$1\\n');"
    }
}
```

#### Flow
```
[{"id":"1f6af4d.b5ccc0b","type":"dsm","z":"57ef434a.058a6c","name":"","x":370,"y":3540,"wires":[["15900fbd.e147b"]]},{"id":"c294a2a6.692a9","type":"inject","z":"57ef434a.058a6c","name":"string w/o linefeed","topic":"addLinefeed","payload":"012345678901234567890","payloadType":"str","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":130,"y":3560,"wires":[["1f6af4d.b5ccc0b"]]},{"id":"31d2c723.083ed8","type":"inject","z":"57ef434a.058a6c","name":"set dsm","topic":"set","payload":"{\"methods\":{\"set\":\"output=false;\",\"addLinefeed\":\"msg.payload = msg.payload.replace(/(.{3})/g,'$1\\\\n');\"}}","payloadType":"json","repeat":"","crontab":"","once":true,"onceDelay":0.1,"x":100,"y":3520,"wires":[["1f6af4d.b5ccc0b"]]},{"id":"15900fbd.e147b","type":"debug","z":"57ef434a.058a6c","name":"","active":true,"tosidebar":true,"console":false,"tostatus":false,"complete":"false","x":550,"y":3540,"wires":[]},{"id":"bb6689e3.97f3f8","type":"comment","z":"57ef434a.058a6c","name":"Adding a new line every 3 chars _______________________________________","info":"","x":290,"y":3460,"wires":[]}]
```
