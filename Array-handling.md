A simple example that shows how to fill a 24 elements array, it adds one element to the beginning of the array and deletes the last one. The array is also stored in a global variable and can be used in any flow.

![array-7 2](https://user-images.githubusercontent.com/5056710/43046694-e15ddcae-8dcc-11e8-8eb7-f873e7993a2c.png)

### Configuration

```
{
    "globalOutput": "hum",
    "stateOutput": "payload",
    "currentState": [],
    "methods": {
        "onTransition": "sm.currentState.unshift(msg.payload);sm.currentState.splice(24, 1);msg.payload=sm.currentState;output=true;",
        "status": {
            "fill": "blue",
            "shape": "dot",
            "text": {
                "get": "JSON.stringify(sm.currentState)"
              }
          }   
    }
}
```

### Flow

```
[{"id":"38eabb07.bdb1d4","type":"dsm","z":"12f1321f.454d1e","name":"array","sm_config":"{\n    \"globalOutput\": \"hum\",\n    \"stateOutput\": \"payload\",\n    \"currentState\": [],\n    \"methods\": {\n        \"onTransition\": \"sm.currentState.unshift(msg.payload);sm.currentState.splice(24, 1);msg.payload=sm.currentState;output=true;\",\n        \"status\": {\n            \"fill\": \"blue\",\n            \"shape\": \"dot\",\n            \"text\": {\n                \"get\": \"JSON.stringify(sm.currentState)\"\n              }\n          }   \n    }\n}\n","x":280,"y":320,"wires":[["5cce0665.e88128"]]},{"id":"2c83a933.c61b16","type":"inject","z":"12f1321f.454d1e","name":"","topic":"","payload":"","payloadType":"date","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":120,"y":260,"wires":[["dff0e37a.7cc6e"]]},{"id":"dff0e37a.7cc6e","type":"random","z":"12f1321f.454d1e","name":"","low":"20","high":"80","inte":"true","property":"payload","x":260,"y":260,"wires":[["38eabb07.bdb1d4"]]},{"id":"5cce0665.e88128","type":"debug","z":"12f1321f.454d1e","name":"","active":true,"tosidebar":false,"console":false,"tostatus":true,"complete":"payload","x":450,"y":300,"wires":[]}]
```
