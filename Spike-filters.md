![dsm13](https://user-images.githubusercontent.com/5056710/42899866-9b00c6f2-8ac7-11e8-90f0-6b668bf8e794.png)

### Configuration

```
{
    "methods": {
        "onTransition": {
            "name": "watchdog",
            "param": 1000
        }       
    }
}
```

### Flow

```
[{"id":"abed31c.25191d","type":"dsm","z":"cb099c1f.9ea6b","name":"spikes filter","sm_config":"{\n    \"methods\": {\n        \"onTransition\": {\n            \"name\": \"watchdog\",\n            \"param\": 1000\n        }       \n    }\n}","x":320,"y":3580,"wires":[["99fba8c3.80caf8"]]},{"id":"4d22efae.c24e9","type":"inject","z":"cb099c1f.9ea6b","name":"","topic":"","payload":"0","payloadType":"num","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":90,"y":3560,"wires":[["abed31c.25191d"]]},{"id":"879bbb31.564e98","type":"inject","z":"cb099c1f.9ea6b","name":"","topic":"","payload":"1","payloadType":"num","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":90,"y":3600,"wires":[["abed31c.25191d"]]},{"id":"99fba8c3.80caf8","type":"debug","z":"cb099c1f.9ea6b","name":"","active":true,"tosidebar":true,"console":false,"tostatus":true,"complete":"payload","x":550,"y":3580,"wires":[]}]
```