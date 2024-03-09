# Include in your dev environment

Maven
```
repositories {
    (...)
	maven {
		name "zigythebirdMods"
		url "https://maven.zigythebird.com/mods"
	}
}
```

ForgeGradle
```
dependencies {
    //The 100000000th mod used to do multi-loader stuff.
    //This is included by the mod itself.
    implementation fg.deobf("zigy.zigysmultiloaderutils:zigysmultiloaderutils-forge-1.20.1:1.2.0")

    implementation fg.deobf("zigy.playeranimatorapi:playeranimatorapi-forge-1.20.1:1.2.0")
}
```
Architectury Loom (Common)
```
dependencies {
    //The 100000000th mod used to do multi-loader stuff.
    //This is included by the mod itself.
    modImplementation "zigy.zigysmultiloaderutils:zigysmultiloaderutils-common-1.20.1:1.2.0"

    modImplementation "zigy.playeranimatorapi:playeranimatorapi-common-1.20.1:1.2.0"
}
```

Fabric Loom
```
dependencies {
    //The 100000000th mod used to do multi-loader stuff.
    //This is included by the mod itself.
    modImplementation "zigy.zigysmultiloaderutils:zigysmultiloaderutils-fabric-1.20.1:1.2.0"

    modImplementation "zigy.playeranimatorapi:playeranimatorapi-fabric-1.20.1:1.2.0"
}
```

Architectury Loom (Forge)
```
dependencies {
    //The 100000000th mod used to do multi-loader stuff.
    //This is included by the mod itself.
    modImplementation "zigy.zigysmultiloaderutils:zigysmultiloaderutils-forge-1.20.1:1.2.0"

    modImplementation "zigy.playeranimatorapi:playeranimatorapi-forge-1.20.1:1.2.0"
}
```

You also need the Player Animator library as a dependency:  
https://github.com/KosmX/minecraftPlayerAnimator  
Player models for actually animating:  
https://github.com/KosmX/emotes/tree/dev/blender

# Mod Downloads
CurseForge: https://www.curseforge.com/minecraft/mc-mods/playeranimatorapi  
Modrinth: https://modrinth.com/mod/playeranimatorapi
