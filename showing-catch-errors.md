![catch_errors](https://user-images.githubusercontent.com/5056710/43366821-dfb903e8-9343-11e8-901c-524db548476d.png)

### Configuration (clear after delay)

```
{
    "data": {
        "delay": 5000
    },
    "methods": {
        "onTransition": "{setTimeout(function() {node.status({});}, sm.data.delay);}",
        "status": {
            "fill": "red",
            "shape": "dot",
            "text": {
                "get": "JSON.stringify(msg.error ? msg.error.message : '')"
            }
        }
    }
}
```

### Configuration (clear by reset)

```
{
    "currentState": "reset",
    "states": {
        "error": {
            "reset": "reset"
        },
        "reset": {
            "error": "error"
        }
    },
    "methods": {
        "error": "sta.text = msg.error ? msg.error.message : ''; sta.fill='red';"
        }
}
```
### Flow:

``` 
[{"id":"74042402.89e6cc","type":"inject","z":"12f1321f.454d1e","name":"","topic":"error","payload":"{\"foo\": bar}","payloadType":"str","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":140,"y":1840,"wires":[["8e9af44c.2227f8"]]},{"id":"8e9af44c.2227f8","type":"json","z":"12f1321f.454d1e","name":"","property":"payload","action":"","pretty":false,"x":330,"y":1860,"wires":[[]]},{"id":"ee324fe0.8e935","type":"inject","z":"12f1321f.454d1e","name":"","topic":"ok","payload":"{\"foo\": \"bar\"}","payloadType":"str","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":140,"y":1880,"wires":[["8e9af44c.2227f8"]]},{"id":"3d1ac782.f98038","type":"dsm","z":"12f1321f.454d1e","name":"","sm_config":"{\n    \"data\": {\n        \"delay\": 5000\n    },\n    \"methods\": {\n        \"reset\": \"setTimeout(function() {node.status({});},5);\",\n        \"onTransition\": \"if(msg.topic !== 'reset') {setTimeout(function() {node.status({});}, sm.data.delay);}\",\n        \"status\": {\n            \"fill\": \"red\",\n            \"shape\": \"dot\",\n            \"text\": {\n                \"get\": \"JSON.stringify(msg.error ? msg.error.message : '')\"\n            }\n        }\n    }\n}","x":330,"y":1940,"wires":[[]]},{"id":"52e3b0d9.0ff58","type":"catch","z":"12f1321f.454d1e","name":"","scope":null,"x":160,"y":1940,"wires":[["3d1ac782.f98038"]]},{"id":"e8c49b4.cd46168","type":"inject","z":"12f1321f.454d1e","name":"reset","topic":"reset","payload":"","payloadType":"date","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":170,"y":2060,"wires":[["4deb3526.34518c"]]},{"id":"4deb3526.34518c","type":"dsm","z":"12f1321f.454d1e","name":"","sm_config":"{\n    \"currentState\": \"reset\",\n    \"states\": {\n        \"error\": {\n            \"reset\": \"reset\"\n        },\n        \"reset\": {\n            \"error\": \"error\"\n        }\n    },\n    \"methods\": {\n        \"error\": \"sta.text = msg.error ? msg.error.message : ''; sta.fill='red';\"\n        }\n}\n","x":330,"y":2020,"wires":[[]]},{"id":"3989eb25.bcb644","type":"catch","z":"12f1321f.454d1e","name":"","scope":null,"x":160,"y":2020,"wires":[["4deb3526.34518c"]]}]
```
