```json
{
    "INFO":{
        "name":"Example",
        "description":"An Example-Project",
        "authors":["FabulousFox"],
        "id":"ex"
    },

    "TARGET":{
        "version":{
            "mc":"1.18.1",
            "fs":"3.2.0-2"
        },
        "path":{
            "datapack":"(BASEDIR)/target-dp",
            "texturepack":"(BASEDIR)/target-rp"
        }
    },

    "SCHEDULES":[
        {
            "timing":"load",
            "path":"main:load"
        },
        {
            "timing":"tick",
            "path":"main:tick"
        }
    ]
}
```

| Json | Description |
| --- | --- |
| NAME | The name of the project |
| MC-VERSION | The Minecraft Version the project is intended for. Currently supported: 1.13-1.18.1 |
| FS3-VERSION | The Foxscript Version the project is intended for |
|  |  |