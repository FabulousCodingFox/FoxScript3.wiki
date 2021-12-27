```json
{
    "KEYWORDS":{}
}
```

The compiler.json has the section "KEYWORDS". This section stores all the keywords being able to be accessed during compiletime. An example would be:

```json
"log":{
    "id":"log",
    "aliases":["log"],
    "openEnding": true,
    "syntax":{
         "1":{
             "essential": true,
             "possibilities":["info","warn","debug"]
         },
         "2":{
             "essential": true,
             "possibilities": null
         }
     },
     "compile":{
         "1==info;2!=null": "say [INFO]: %[overflow]",
         "1==warn;2!=null": "say [WARN]: %[overflow]",
         "1==debug;2!=null": "say [DEBUG]: %[overflow]"
     }
}
```

| json | description |
| --- | --- |
| id | The id, no influence on the config |
| aliases | The keywords that lead to this |
| openEnding | Whether the command accepts infinite arguments after the defined ones. usefull for commands like /say |
| syntax | --- |
| compile | This contains the statements that lead to a certain compiled phrase. The key is a check, seperated by ";"(and) and can check if certain arguments(1,2,...) are a certain String or not there. In the value, certain keys like willl be replaced with the following: %[1]-->Argument 1, %[2]-->Argument 2, ..., %[overflow]-->The text that is not an argument, only accessible when openEnding=True
- test
