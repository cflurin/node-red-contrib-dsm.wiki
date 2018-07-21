In this use case the CO2 value (e.g. from a netatmo weather station) is triggered periodically. The `dsm` node only sends a notification when the high level or the low level is crossed. The `currentState` is additionally stored in the global variable `co2_level`.

![dsm4](https://user-images.githubusercontent.com/5056710/41459143-f31ab798-7088-11e8-9687-f6eff855b8db.jpeg)

### Configuration:

```
{
    "globalOutput": "co2_level",
    "currentState": "low_level",
    "states": {
        "low_level": {
            "cross_high": "high_level"
        },
        "high_level": {
            "cross_low": "low_level"
        }
    }
}
```
### Flow:

```
[{"id":"fec0d714.c48098","type":"inject","z":"57ef434a.058a6c","name":"","topic":"","payload":"{\"value\": 900}","payloadType":"json","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":110,"y":2300,"wires":[["91e703dd.47807"]]},{"id":"5c408650.a4fef8","type":"inject","z":"57ef434a.058a6c","name":"","topic":"","payload":"{\"value\": 1050}","payloadType":"json","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":120,"y":2260,"wires":[["91e703dd.47807"]]},{"id":"da9e6300.70b06","type":"debug","z":"57ef434a.058a6c","name":"","active":true,"tosidebar":true,"console":false,"tostatus":false,"complete":"payload","x":750,"y":2400,"wires":[]},{"id":"91e703dd.47807","type":"change","z":"57ef434a.058a6c","name":"","rules":[{"t":"set","p":"topic","pt":"msg","to":"(\t$v := $number(payload.value);\t($v < 800) ? \"cross_low\" :\t($v > 1000) ? \"cross_high\" : \"inter\" \t)","tot":"jsonata"}],"action":"","property":"","from":"","to":"","reg":false,"x":320,"y":2300,"wires":[["19f8dc9d.a4d013","544e5310.c33d6c"]]},{"id":"22d09af1.df2216","type":"inject","z":"57ef434a.058a6c","name":"","topic":"","payload":"{\"value\": 750}","payloadType":"json","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":110,"y":2340,"wires":[["91e703dd.47807"]]},{"id":"6b0cffd7.b6617","type":"inject","z":"57ef434a.058a6c","name":"set","topic":"set","payload":"{\"globalOutput\":\"co2_level\",\"currentState\":\"low_level\",\"states\":{\"low_level\":{\"cross_high\":\"high_level\"},\"high_level\":{\"cross_low\":\"low_level\"}}}","payloadType":"json","repeat":"","crontab":"","once":true,"onceDelay":0.1,"x":210,"y":2400,"wires":[["19f8dc9d.a4d013"]]},{"id":"19f8dc9d.a4d013","type":"dsm","z":"57ef434a.058a6c","name":"","x":350,"y":2400,"wires":[["b84cc9d9.c69fc8"]]},{"id":"26796bec.eff044","type":"template","z":"57ef434a.058a6c","name":"","field":"payload","fieldType":"msg","format":"handlebars","syntax":"mustache","template":"co2 = {{payload.value}} ppm","output":"str","x":600,"y":2400,"wires":[["da9e6300.70b06"]]},{"id":"bc63ab7b.1d0848","type":"comment","z":"57ef434a.058a6c","name":"CO2 Notification _____________________________________________________________","info":"","x":320,"y":2200,"wires":[]},{"id":"d7c905cb.2da838","type":"comment","z":"57ef434a.058a6c","name":"send a notification e.g to pushover","info":"","x":680,"y":2360,"wires":[]},{"id":"b84cc9d9.c69fc8","type":"switch","z":"57ef434a.058a6c","name":"","property":"payload.value","propertyType":"msg","rules":[{"t":"nnull"}],"checkall":"true","repair":false,"outputs":1,"x":470,"y":2400,"wires":[["26796bec.eff044"]]},{"id":"544e5310.c33d6c","type":"debug","z":"57ef434a.058a6c","name":"","active":true,"tosidebar":true,"console":false,"tostatus":false,"complete":"true","x":540,"y":2300,"wires":[]}]
```

### Simplified and improved flow using version 0.7.1 and higher.

![dsm16](https://user-images.githubusercontent.com/5056710/43015917-506d5818-8c51-11e8-8efe-b351f758f976.png)

### Flow:

```
[{"id":"85a8e75.de99018","type":"inject","z":"57ef434a.058a6c","name":"","topic":"","payload":"{\"value\": 900}","payloadType":"json","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":110,"y":2780,"wires":[["48b6c5d.5f88a3c"]]},{"id":"8bb567e2.eb33d8","type":"inject","z":"57ef434a.058a6c","name":"","topic":"","payload":"{\"value\": 1050}","payloadType":"json","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":120,"y":2740,"wires":[["48b6c5d.5f88a3c"]]},{"id":"fc024b3b.4235c8","type":"debug","z":"57ef434a.058a6c","name":"","active":true,"tosidebar":true,"console":false,"tostatus":true,"complete":"payload","x":630,"y":2780,"wires":[]},{"id":"92878a5f.9c2ad8","type":"inject","z":"57ef434a.058a6c","name":"","topic":"","payload":"{\"value\": 750}","payloadType":"json","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":110,"y":2820,"wires":[["48b6c5d.5f88a3c"]]},{"id":"158162ae.56853d","type":"dsm","z":"57ef434a.058a6c","name":"CO2","sm_config":"{\n\t\"globalOutput\": \"co2_level\",\n\t\"currentState\": \"low_level\",\n\t\"states\": {\n\t\t\"low_level\": {\n\t\t\t\"cross_high\": \"high_level\",\n\t\t\t\"inter\": \"inter_level\"\n\t\t},\n\t\t\"high_level\": {\n\t\t\t\"cross_low\": \"low_level\",\n\t\t\t\"inter\": \"inter_level\"\n\t\t},\n\t\t\"inter_level\": {\n\t\t    \"cross_high\": \"high_level\",\n\t\t    \"cross_low\": \"low_level\"\n\t\t}\n\t},\n\t\"methods\": {\n\t    \"onTransition\": \"msg.payload = 'co2 = '+msg.payload.value+' ppm'; if (sm.currentState === 'high_level'){sta.fill='yellow';} else if(sm.currentState === 'low_level') {sta.fill='green';} else {sta.fill='grey';output=false;}\",\n\t    \"status\": {\n            \"shape\": \"dot\",\n            \"text\": {\n                \"get\": \"sm.currentState\"\n            }\n        }\n\t}\n}","x":460,"y":2780,"wires":[["fc024b3b.4235c8"]]},{"id":"48b6c5d.5f88a3c","type":"dsm","z":"57ef434a.058a6c","name":"topic","sm_config":"{\n    \"methods\": {\n        \"onTransition\": \"if(msg.payload.value<800) {msg.topic='cross_low';sta.fill='green';} else if(msg.payload.value>1000) {msg.topic='cross_high';sta.fill='yellow';} else {msg.topic='inter';sta.fill='grey';}\",\n        \"status\": {\n            \"shape\": \"dot\",\n            \"text\": {\n                \"get\": \"JSON.stringify(msg.payload)\"\n            }\n        }\n    }\n}","x":300,"y":2780,"wires":[["158162ae.56853d"]]}]
```
