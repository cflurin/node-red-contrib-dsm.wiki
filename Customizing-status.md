![dsm14](https://user-images.githubusercontent.com/5056710/43001735-9193afc0-8c26-11e8-911e-50206607694c.png)


### Configuration

```
{
    "methods": {
        "onTransition": "output=true;if(msg.payload.includes('green')) {sta.fill='green'} else if(msg.payload.includes('yellow')) {sta.fill='yellow'} else {sta.fill='grey'}",
        "status": {
            "shape": "dot",
            "text": {
                "get": "JSON.stringify(msg.payload)"
            }
        }
    }
}
```

### Flow

```
[{"id":"b4bb1c58.39ef9","type":"dsm","z":"cb099c1f.9ea6b","name":"dsm status","sm_config":"{\n    \"methods\": {\n        \"onTransition\": \"output=true;if(msg.payload.includes('green')) {sta.fill='green'} else if(msg.payload.includes('yellow')) {sta.fill='yellow'} else {sta.fill='grey'}\",\n        \"status\": {\n            \"shape\": \"dot\",\n            \"text\": {\n                \"get\": \"JSON.stringify(msg.payload)\"\n            }\n        }\n    }\n}","x":420,"y":4160,"wires":[["4b13d678.84f878"]]},{"id":"aeae5ec5.6d223","type":"inject","z":"cb099c1f.9ea6b","name":"","topic":"","payload":"I'm a green msg","payloadType":"str","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":120,"y":4140,"wires":[["b4bb1c58.39ef9"]]},{"id":"149e1f0.137a4e1","type":"inject","z":"cb099c1f.9ea6b","name":"","topic":"","payload":"I'm a yellow msg","payloadType":"str","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":120,"y":4180,"wires":[["b4bb1c58.39ef9"]]},{"id":"5e4fd233.1607bc","type":"inject","z":"cb099c1f.9ea6b","name":"","topic":"","payload":"I'm a different msg","payloadType":"str","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":130,"y":4220,"wires":[["b4bb1c58.39ef9"]]},{"id":"4b13d678.84f878","type":"debug","z":"cb099c1f.9ea6b","name":"","active":true,"tosidebar":false,"console":false,"tostatus":true,"complete":"payload","x":630,"y":4160,"wires":[]}]
```