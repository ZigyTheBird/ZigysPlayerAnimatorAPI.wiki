# Include in your dev environment

Maven
```
repositories {
    (...)
    mavenCentral()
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
    implementation fg.deobf("zigy.zigysmultiloaderutils:zigysmultiloaderutils-forge-$project.minecraft_version:1.2.2")

    implementation fg.deobf("zigy.playeranimatorapi:playeranimatorapi-forge-$project.minecraft_version:1.3.2")
}
```
Architectury Loom (Common)
```
dependencies {
    //The 100000000th mod used to do multi-loader stuff.
    //This is included by the mod itself.
    modImplementation "zigy.zigysmultiloaderutils:zigysmultiloaderutils-common-$rootProject.minecraft_version:1.2.2"

    modImplementation "zigy.playeranimatorapi:playeranimatorapi-common-$rootProject.minecraft_version:1.3.2"
}
```

Fabric Loom
```
dependencies {
    //The 100000000th mod used to do multi-loader stuff.
    //This is included by the mod itself.
    modImplementation "zigy.zigysmultiloaderutils:zigysmultiloaderutils-fabric-$project.minecraft_version:1.2.2"

    modImplementation "zigy.playeranimatorapi:playeranimatorapi-fabric-$project.minecraft_version:1.3.2"
}
```

Architectury Loom (Forge)
```
dependencies {
    //The 100000000th mod used to do multi-loader stuff.
    //This is included by the mod itself.
    modImplementation "zigy.zigysmultiloaderutils:zigysmultiloaderutils-forge-$rootProject.minecraft_version:1.2.2"

    modImplementation "zigy.playeranimatorapi:playeranimatorapi-forge-$rootProject.minecraft_version:1.3.2"

    //External library included by the mod listed here because Architectury can be weird sometimes.
    implementation 'org.javassist:javassist:3.30.2-GA'
    forgeRuntimeLibrary 'org.javassist:javassist:3.30.2-GA'
}
```

You also need the Player Animator library as a dependency:  
https://github.com/KosmX/minecraftPlayerAnimator  
Player models for actually animating:  
https://github.com/KosmX/emotes/tree/dev/blender

# Mod Downloads
CurseForge: https://www.curseforge.com/minecraft/mc-mods/playeranimatorapi  
Modrinth: https://modrinth.com/mod/playeranimatorapi
