Often you have to collect multiple values before you can control devices or generally go ahead with the flow. Although node-red offers more ways to achieve this task using the dsm node can be an alternativ solution.

![dsm6](https://user-images.githubusercontent.com/5056710/42419730-bd5f2802-82ba-11e8-9937-29dcd0226b3e.jpeg)

#### Configuration
```
{
    "currentState": "empty",
    "states": {
        "empty": {
            "setData": "filling"
        },
        "filling": {
            "setData": "filling",
            "getData": "empty"
        }
    },
    "data": {
        "indoor": 0,
        "outdoor": 0
    },
    "methods": {
        "set": "output=false;",
        "setData": "sm.data[msg.payload.name]=msg.payload.value;output=false;",
        "getData": "msg.payload=RED.util.cloneMessage(sm.data);sm.data.indoor=0;sm.data.outdoor=0;"
    }
}
```

#### Flow
```
[{"id":"48905e8f.4fe55","type":"inject","z":"57ef434a.058a6c","name":"indoor","topic":"setData","payload":"{\"name\": \"indoor\", \"value\": 20.5}","payloadType":"json","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":90,"y":2880,"wires":[["c4e4f5d.9ae6508"]]},{"id":"a14c136c.5d301","type":"inject","z":"57ef434a.058a6c","name":"","topic":"getData","payload":"my values","payloadType":"str","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":130,"y":2960,"wires":[["c4e4f5d.9ae6508"]]},{"id":"1f68876c.69e769","type":"inject","z":"57ef434a.058a6c","name":"set","topic":"set","payload":"{\"currentState\":\"empty\",\"states\":{\"empty\":{\"setData\":\"filling\"},\"filling\":{\"setData\":\"filling\",\"getData\":\"empty\"}},\"data\":{\"indoor\":0,\"outdoor\":0},\"methods\":{\"set\":\"output=false;\",\"setData\":\"sm.data[msg.payload.name]=msg.payload.value;output=false;\",\"getData\":\"msg.payload=RED.util.cloneMessage(sm.data);sm.data.indoor=0;sm.data.outdoor=0;\"}}","payloadType":"json","repeat":"","crontab":"","once":true,"onceDelay":0.1,"x":90,"y":2840,"wires":[["c4e4f5d.9ae6508"]]},{"id":"c4e4f5d.9ae6508","type":"dsm","z":"57ef434a.058a6c","name":"","x":350,"y":2900,"wires":[["838c9686.359db8"]]},{"id":"3c5e9f76.98b9","type":"inject","z":"57ef434a.058a6c","name":"outdoor","topic":"setData","payload":"{\"name\": \"outdoor\", \"value\": 27.2}","payloadType":"json","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":90,"y":2920,"wires":[["c4e4f5d.9ae6508"]]},{"id":"838c9686.359db8","type":"debug","z":"57ef434a.058a6c","name":"","active":true,"tosidebar":true,"console":false,"tostatus":false,"complete":"false","x":510,"y":2900,"wires":[]},{"id":"ce011ef8.24adf","type":"comment","z":"57ef434a.058a6c","name":"Collecting multiple values _______________________________________","info":"","x":270,"y":2780,"wires":[]}]
```
