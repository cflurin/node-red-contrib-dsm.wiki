As per definition node-red nodes have only one input. If you need to evaluate two values, node-red offers several solutions using context variables (global or flow). One easy way is to use a state machine.

![dsm11](https://user-images.githubusercontent.com/5056710/42873846-279e03ce-8a80-11e8-8269-9b608738c4d4.png)

### Configuration

```
{
    "currentState": "a0b0",
    "stateOutput": "payload",
    "states": {
        "a0b0": {
            "a1": "a1b0",
            "b1": "a0b1"
        },
        "a1b0": {
            "a0": "a0b0",
            "b1": "a1b1"            
        },
        "a0b1": {
            "a1": "a1b1",
            "b0": "a0b0"            
        },
        "a1b1": {
            "a0": "a0b1",
            "b0": "a1b0"            
        }
    },
    "methods": {
       "onTransition" :"msg.payload = sm.currentState === 'a1b1'? 'c1': 'c0';"
    }
}

```

### Flow

```
[{"id":"12aa0e2d.072192","type":"dsm","z":"cb099c1f.9ea6b","name":"c = a AND b","sm_config":"{\n    \"currentState\": \"a0b0\",\n    \"stateOutput\": \"payload\",\n    \"states\": {\n        \"a0b0\": {\n            \"a1\": \"a1b0\",\n            \"b1\": \"a0b1\"\n        },\n        \"a1b0\": {\n            \"a0\": \"a0b0\",\n            \"b1\": \"a1b1\"            \n        },\n        \"a0b1\": {\n            \"a1\": \"a1b1\",\n            \"b0\": \"a0b0\"            \n        },\n        \"a1b1\": {\n            \"a0\": \"a0b1\",\n            \"b0\": \"a1b0\"            \n        }\n    },\n    \"methods\": {\n       \"onTransition\" :\"msg.payload = sm.currentState === 'a1b1'? 'c1': 'c0';\"\n    }\n}\n","x":360,"y":3420,"wires":[["e392e84e.137dc8"]]},{"id":"39174a32.2f7366","type":"inject","z":"cb099c1f.9ea6b","name":"a0","topic":"a0","payload":"","payloadType":"date","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":110,"y":3340,"wires":[["12aa0e2d.072192"]]},{"id":"372ddfdc.aa33b","type":"inject","z":"cb099c1f.9ea6b","name":"b1","topic":"b1","payload":"","payloadType":"date","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":110,"y":3480,"wires":[["12aa0e2d.072192"]]},{"id":"6a3e3908.8817f8","type":"inject","z":"cb099c1f.9ea6b","name":"b0","topic":"b0","payload":"","payloadType":"date","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":110,"y":3440,"wires":[["12aa0e2d.072192"]]},{"id":"3265d5f8.df871a","type":"inject","z":"cb099c1f.9ea6b","name":"a1","topic":"a1","payload":"","payloadType":"date","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":110,"y":3380,"wires":[["12aa0e2d.072192"]]},{"id":"e392e84e.137dc8","type":"debug","z":"cb099c1f.9ea6b","name":"","active":true,"tosidebar":false,"console":false,"tostatus":true,"complete":"payload","x":570,"y":3420,"wires":[]}]
```
