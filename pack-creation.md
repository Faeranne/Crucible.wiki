Mod pack are made from a pack.json and an associated set of downloads.

pack.json
```
{
    "mods": [
        {
            //Required:
            "modid": "Example Mod",
            "name": "example",
            "file": "AetherCraft.jar",
            //Optional:
            "description": "An example mod you can include!",
            "version": "1.7.10-1.4.5.68",
            "mcversion": "1.7.10",
            "url": "",
            "updateUrl": "",
            "authorList": [
                "Joe Bob"
            ],
            "credits": "",
            "logoFile": "",
            "screenshots": [],
            "parent": "",
            "requiredMods": [],
            "dependencies": []
        }
    ],
    "name": "Example Pack",
    "args": "-Xmx2G -XX:MaxPermSize=256m",
    "forge": "1.7.10-Forge10.13.2.1230", //exact version as in the .minecraft/versions folder
    "url": "http://example.com/examplepack/mods" //where the mods *.jar files are served
}
```