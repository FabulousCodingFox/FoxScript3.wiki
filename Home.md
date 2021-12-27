Welcome to the FoxScript3 wiki!

## General Overview
- [Roadmap](https://github.com/FabulousCodingFox/FoxScript3/wiki/Progress-and-Roadmap)

## Tutorials
- [Adding custom Keywords/Commands](https://github.com/FabulousCodingFox/FoxScript3/wiki/Adding-new-Keywords-in-compiler.json)
- [How-To setup a project.json](https://github.com/FabulousCodingFox/FoxScript3/wiki/project.json)

## Quickstart

```python
import Compiler

projectPath = "C:/Users/name/Desktop/FoxScriptV3/project-example"
compilePath = "C:/Users/name/Desktop/FoxScriptV3/compiled"

compiler = Compiler.Compiler(projectPath,compilePath)
compiler.main()
```

The project must have the following folder structure:

```
├─project.json
│
├─namespace
│ ├─#tags
│ │  └─blocks
│ │    └─myblocks.json
│ ├─somefile.fs3
│ ├─anotherfile.mcfunction
│ └───afolder
│     └─yetanotherfile.foxscript
```

All files that can be read by Foxscript end with ".fs3", ".mcfunction" or ".foxscript"
