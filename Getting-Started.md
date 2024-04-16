# Introduction
Hello there!  
This mod relies on the [Player Animator](https://github.com/KosmX/minecraftPlayerAnimator) mod for actually animating the player so you will need to add it to the dependencies it as well.  
You can find the essentials for animating the player [here](https://github.com/ZigyTheBird/ZigysPlayerAnimatorAPI/wiki/How-to-make-an-animation) and [here](https://github.com/ZigyTheBird/ZigysPlayerAnimatorAPI/wiki/How-to-play-or-stop-player-animations), if you are a beginner then the other wiki pages might cause a lot of confusion.  
You can see examples of the features of the mod being used [here](https://github.com/ZigyTheBird/ZigysPlayerAnimatorAPI/wiki/Examples).  
If you ever need any help contact me on discord, my username is `zigythebird`.  
This relatively ambitious mod is only maintained by one person (me) so if you spot any bugs be sure to make a [GitHub issue](https://github.com/ZigyTheBird/ZigysPlayerAnimatorAPI/issues?q=is%3Aissue+is%3Aopen+sort%3Aupdated-desc).

# Mod Downloads
CurseForge: https://www.curseforge.com/minecraft/mc-mods/playeranimatorapi  
Modrinth: https://modrinth.com/mod/playeranimatorapi

# Including the library in your dev environment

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
