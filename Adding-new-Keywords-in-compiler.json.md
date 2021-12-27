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