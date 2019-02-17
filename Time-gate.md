The `time-gate` dsm combines some properties of timer/scheduler nodes and make it easy to use for severals use cases.

In the configuration you can set the on and off time, inside this time-range the messages are passed through.

**Note1:** Please, install the latest dsm version.

**Note2:** If `suncalc` isn't already installed, please install suncalc in your user directory e.g. `/home/pi/.node-red `

![time-gate](https://user-images.githubusercontent.com/5056710/52911908-68777880-32aa-11e9-9084-e931987053e1.png)

### Settings

```
    "data": {
        "on": "sunrise",
        "off": "14:00",
        "day": {
            "Sun": true,
            "Mon": true,
            "Tue": true,
            "Wed": true,
            "Thu": true,
            "Fri": true,
            "Sat": true
        },
        "lat": 51.2,
        "lon": -1.4
    },
```

* "on": [00:00 ... 23:59] or a valid [suncalc](https://github.com/mourner/suncalc) property.
* "off": [00:00 ... 23:59] or a valid [suncalc](https://github.com/mourner/suncalc) property.
* "day": true > active, false > inactive
* "lat": latitude
* "lon": longitude

### Configuration
```
{
    "triggerInput": "cmd",
    "stateOutput": "currentState",
    "currentState": "off",
    "states": {
        "off": {
            "switch_on": "on"
        },
        "on": {
            "switch_off": "off"
        }
    },
    "doc": {
        "sun_pos": "sunrise, sunset, dawn, dusk, goldenHour, ... see suncalc",
        "suncalc-link": "https://github.com/mourner/suncalc"      
    },
    "data": {
        "on": "sunrise",
        "off": "14:00",
        "day": {
            "Sun": true,
            "Mon": true,
            "Tue": true,
            "Wed": true,
            "Thu": true,
            "Fri": true,
            "Sat": true
        },
        "lat": 51.2,
        "lon": -1.4
    },
    "dn": ["Sun", "Mon", "Tue", "Wed", "Thu", "Fri", "Sat"],
    "methods": {
        "init": [
            "sm.suncalc = require('suncalc');",
            
            "sm.getm = function (t) {",
                "var arr = t.split(':');",
                "return parseInt(arr[0])*60 + parseInt(arr[1]);",
            "};",
            
            "sm.gethhmm = function (d, pos) {",
                "sm.time = sm.suncalc.getTimes(d, sm.data.lat, sm.data.lon)[pos];",
                "return sm.time.getUTCHours() + ':' + sm.time.getUTCMinutes();",
            "};"
        ],
        "default": [
            "var d = new Date();",
            "if (!sm.data.on.includes(':')) {",
                "sm.on = sm.gethhmm(d, sm.data.on);",
            "} else {",
                "sm.on = sm.data.on;",
            "}",
            "sm.on_m = sm.getm(sm.on);",

            "if (!sm.data.off.includes(':')) {",
                "sm.off = sm.gethhmm(d, sm.data.off);",
            "} else {",
                "sm.off = sm.data.off;",
            "}",
            "sm.off_m = sm.getm(sm.off);",

            "sm.now = pad(d.getHours()) + ':' + pad(d.getMinutes());",
            "sm.mins = d.getHours()*60 + d.getMinutes();",
            "sm.day = sm.dn[d.getDay()];",
            
            "if (sm.mins >= sm.on_m && sm.mins <= sm.off_m && sm.data.day[sm.day]) {",
                "resume('switch_on', msg);",
            "} else {",
                "resume('switch_off', msg);",
            "}",
            "output = false;"
        ],
        "switch_on": [
            "sm.fill = 'yellow';",
            "output = true;"    
        ],
        "switch_off": [
            "sm.fill = 'blue';",
            "output = false;"    
        ],
        "status": {
            "fill": {
                "get": "sm.fill || 'grey';"
            },
            "shape": "dot",
            "text": {
                "get": "sm.now + ' [on: ' + sm.on + ' - off: ' + sm.off + ']';"
            }
        }
    }
}
```

### Flow

```
[{"id":"5fb1d99.fe69b28","type":"inject","z":"ac4aa9f6.c24288","name":"","topic":"","payload":"my msg","payloadType":"str","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":150,"y":2640,"wires":[["d6123332.a561c"]]},{"id":"d6123332.a561c","type":"dsm","z":"ac4aa9f6.c24288","name":"time gate","sm_config":"{\n    \"triggerInput\": \"cmd\",\n    \"stateOutput\": \"currentState\",\n    \"currentState\": \"off\",\n    \"states\": {\n        \"off\": {\n            \"switch_on\": \"on\"\n        },\n        \"on\": {\n            \"switch_off\": \"off\"\n        }\n    },\n    \"doc\": {\n        \"sun_pos\": \"sunrise, sunset, dawn, dusk, goldenHour, ... see suncalc\",\n        \"suncalc-link\": \"https://github.com/mourner/suncalc\"      \n    },\n    \"data\": {\n        \"on\": \"sunrise\",\n        \"off\": \"14:00\",\n        \"day\": {\n            \"Sun\": true,\n            \"Mon\": true,\n            \"Tue\": true,\n            \"Wed\": true,\n            \"Thu\": true,\n            \"Fri\": true,\n            \"Sat\": true\n        },\n        \"lat\": 51.2,\n        \"lon\": -1.4\n    },\n    \"dn\": [\"Sun\", \"Mon\", \"Tue\", \"Wed\", \"Thu\", \"Fri\", \"Sat\"],\n    \"methods\": {\n        \"init\": [\n            \"sm.suncalc = require('suncalc');\",\n            \n            \"sm.getm = function (t) {\",\n                \"var arr = t.split(':');\",\n                \"return parseInt(arr[0])*60 + parseInt(arr[1]);\",\n            \"};\",\n            \n            \"sm.gethhmm = function (d, pos) {\",\n                \"sm.time = sm.suncalc.getTimes(d, sm.data.lat, sm.data.lon)[pos];\",\n                \"return sm.time.getUTCHours() + ':' + sm.time.getUTCMinutes();\",\n            \"};\"\n        ],\n        \"default\": [\n            \"var d = new Date();\",\n            \"if (!sm.data.on.includes(':')) {\",\n                \"sm.on = sm.gethhmm(d, sm.data.on);\",\n            \"} else {\",\n                \"sm.on = sm.data.on;\",\n            \"}\",\n            \"sm.on_m = sm.getm(sm.on);\",\n\n            \"if (!sm.data.off.includes(':')) {\",\n                \"sm.off = sm.gethhmm(d, sm.data.off);\",\n            \"} else {\",\n                \"sm.off = sm.data.off;\",\n            \"}\",\n            \"sm.off_m = sm.getm(sm.off);\",\n\n            \"sm.now = pad(d.getHours()) + ':' + pad(d.getMinutes());\",\n            \"sm.mins = d.getHours()*60 + d.getMinutes();\",\n            \"sm.day = sm.dn[d.getDay()];\",\n            \n            \"if (sm.mins >= sm.on_m && sm.mins <= sm.off_m && sm.data.day[sm.day]) {\",\n                \"resume('switch_on', msg);\",\n            \"} else {\",\n                \"resume('switch_off', msg);\",\n            \"}\",\n            \"output = false;\"\n        ],\n        \"switch_on\": [\n            \"sm.fill = 'yellow';\",\n            \"output = true;\"    \n        ],\n        \"switch_off\": [\n            \"sm.fill = 'blue';\",\n            \"output = false;\"    \n        ],\n        \"status\": {\n            \"fill\": {\n                \"get\": \"sm.fill || 'grey';\"\n            },\n            \"shape\": \"dot\",\n            \"text\": {\n                \"get\": \"sm.now + ' [on: ' + sm.on + ' - off: ' + sm.off + ']';\"\n            }\n        }\n    }\n}","x":310,"y":2640,"wires":[["d459100f.8c55b"]]},{"id":"d459100f.8c55b","type":"debug","z":"ac4aa9f6.c24288","name":"","active":true,"tosidebar":true,"console":false,"tostatus":false,"complete":"true","x":470,"y":2640,"wires":[]}]
```
