Version 0.4.0 and higher supports data and methods. In this example a delay time is set in the dsm-data.

![dsm5](https://user-images.githubusercontent.com/5056710/42327857-169a0018-806d-11e8-8927-67ec16053e14.jpeg)

### Configuration:
```
{
    "globalOutput": "delay",
    "data": {
        "delay": 2000
    },
    "methods": {
        "set": "output=false;",
        "set_delay": "sm.data.delay = msg.payload;output=false;",
        "get_delay": "msg.delay = sm.data.delay;"
    }
}
```

**Note:** `output=false` will prevent an msg output.
