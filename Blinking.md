A flow to blink a LED (Raspberry Pi pin).
Settings are provided for on/off time and the number of blinks. Optionally the output `on/off = 1/0` can be set to `true/false`, `"on"/"off"` or whatever you need.

![blinking](https://user-images.githubusercontent.com/5056710/50776229-c4f17c00-1298-11e9-8610-278799e1f172.png)

### Configuration

```
{
	"currentState": "idle",
	"states": {
		"idle": {
			"start": "on",
			"stop": "idle"
		},
		"on": {
			"turn_off": "off",
			"stop": "idle"
		},
		"off": {
			"turn_on": "on",
			"stop": "idle"
		}
	},
	"data": {
		"on": 1,
		"off": 0,
		"on_time": 1000,
		"off_time": 1000,
		"blinks": 3,
		"count": 0
	},
	"methods": {
		"init": [
			"sm.schedule = function(tran, delay, msg) {",
			"   timeout.id = setTimeout(function() {",
			"       resume(tran, msg)",
			"   },delay);",
			"};",
			"sta.fill = 'grey';"
		],
		"onBeforeTransition": [
			"if (!msg.topic) msg.topic = 'start';",
			"if (msg.blinks) sm.data.blinks = msg.blinks;",
			"if (msg.on_time) sm.data.on_time = msg.on_time;",
			"if (msg.off_time) sm.data.off_time = msg.off_time;"
		],
		"start": [
			"sm.data.count = sm.data.blinks;",
			"resume('turn_on', msg);",
			"output = false;"
		],
		"turn_on": [
			"if (sm.data.count) {",
			"   sm.schedule('turn_off', sm.data.on_time, msg);",
			"   sm.data.count--;",
			"   sm.fill = 'yellow';",
			"   msg.payload = sm.data.on;",
			"   output = true;",
			"} else {",
			"   sm.currentState = 'idle';",
			"   sm.fill = 'grey';",
			"   output = false;",
			"}"
		],
		"turn_off": [
			"sm.schedule('turn_on', sm.data.off_time, msg);",
			"sm.fill = 'blue';",
			"msg.payload = sm.data.off;"
		],
		"stop": [
			"clearTimeout(timeout.id);",
			"sm.fill = 'grey';",
			"msg.payload = sm.data.off;"
		],
		"status": {
			"fill": {
				"get": "sm.fill;"
			},
			"shape": "dot",
			"text": {
				"get": "sm.currentState;"
			}
		}
	}
}
```

### Flow

```
[{"id":"3214e93b.a10516","type":"debug","z":"66646ca8.e97654","name":"","active":true,"tosidebar":true,"console":false,"tostatus":false,"complete":"false","x":450,"y":2020,"wires":[]},{"id":"47a5ff23.ee761","type":"inject","z":"66646ca8.e97654","name":"","topic":"start","payload":"","payloadType":"str","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":130,"y":2000,"wires":[["8f3785d2.cbc978"]]},{"id":"8f3785d2.cbc978","type":"dsm","z":"66646ca8.e97654","name":"blinking","sm_config":"{\n\t\"currentState\": \"idle\",\n\t\"states\": {\n\t\t\"idle\": {\n\t\t\t\"start\": \"on\",\n\t\t\t\"stop\": \"idle\"\n\t\t},\n\t\t\"on\": {\n\t\t\t\"turn_off\": \"off\",\n\t\t\t\"stop\": \"idle\"\n\t\t},\n\t\t\"off\": {\n\t\t\t\"turn_on\": \"on\",\n\t\t\t\"stop\": \"idle\"\n\t\t}\n\t},\n\t\"data\": {\n\t\t\"on\": 1,\n\t\t\"off\": 0,\n\t\t\"on_time\": 1000,\n\t\t\"off_time\": 1000,\n\t\t\"blinks\": 3,\n\t\t\"count\": 0\n\t},\n\t\"methods\": {\n\t\t\"init\": [\n\t\t\t\"sm.schedule = function(tran, delay, msg) {\",\n\t\t\t\"   timeout.id = setTimeout(function() {\",\n\t\t\t\"       resume(tran, msg)\",\n\t\t\t\"   },delay);\",\n\t\t\t\"};\",\n\t\t\t\"sta.fill = 'grey';\"\n\t\t],\n\t\t\"onBeforeTransition\": [\n\t\t\t\"if (!msg.topic) msg.topic = 'start';\",\n\t\t\t\"if (msg.blinks) sm.data.blinks = msg.blinks;\",\n\t\t\t\"if (msg.on_time) sm.data.on_time = msg.on_time;\",\n\t\t\t\"if (msg.off_time) sm.data.off_time = msg.off_time;\"\n\t\t],\n\t\t\"start\": [\n\t\t\t\"sm.data.count = sm.data.blinks;\",\n\t\t\t\"resume('turn_on', msg);\",\n\t\t\t\"output = false;\"\n\t\t],\n\t\t\"turn_on\": [\n\t\t\t\"if (sm.data.count) {\",\n\t\t\t\"   sm.schedule('turn_off', sm.data.on_time, msg);\",\n\t\t\t\"   sm.data.count--;\",\n\t\t\t\"   sm.fill = 'yellow';\",\n\t\t\t\"   msg.payload = sm.data.on;\",\n\t\t\t\"   output = true;\",\n\t\t\t\"} else {\",\n\t\t\t\"   sm.currentState = 'idle';\",\n\t\t\t\"   sm.fill = 'grey';\",\n\t\t\t\"   output = false;\",\n\t\t\t\"}\"\n\t\t],\n\t\t\"turn_off\": [\n\t\t\t\"sm.schedule('turn_on', sm.data.off_time, msg);\",\n\t\t\t\"sm.fill = 'blue';\",\n\t\t\t\"msg.payload = sm.data.off;\"\n\t\t],\n\t\t\"stop\": [\n\t\t\t\"clearTimeout(timeout.id);\",\n\t\t\t\"sm.fill = 'grey';\",\n\t\t\t\"msg.payload = sm.data.off;\"\n\t\t],\n\t\t\"status\": {\n\t\t\t\"fill\": {\n\t\t\t\t\"get\": \"sm.fill;\"\n\t\t\t},\n\t\t\t\"shape\": \"dot\",\n\t\t\t\"text\": {\n\t\t\t\t\"get\": \"sm.currentState;\"\n\t\t\t}\n\t\t}\n\t}\n}","x":290,"y":2020,"wires":[["3214e93b.a10516"]]},{"id":"20535161.c14a2e","type":"inject","z":"66646ca8.e97654","name":"","topic":"stop","payload":"","payloadType":"str","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":130,"y":2040,"wires":[["8f3785d2.cbc978"]]}]
```