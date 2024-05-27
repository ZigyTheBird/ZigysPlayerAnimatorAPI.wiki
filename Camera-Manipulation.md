The [AbstractCameraModifier](https://github.com/ZigyTheBird/ZigysPlayerAnimatorAPI/blob/dev/common/src/main/java/zigy/playeranimatorapi/modifier/AbstractCameraModifier.java) class allows you to make modifiers that move and rotate the camera by overriding the get3DCameraTransform method.  
The `playeranimatorapi:headposboundcamera` and `playeranimatorapi:headrotboundcamera` modifiers are the two modifiers included with the mod using this feature the former making the camera moving according to the head animation and the latter doing the same for rotation.  
There is an example in the examples section making use of both.

> [!WARNING]  
> The headposboundcamera modifier probably will run into issues if the head has any roll rotation.  
> I might bother fixing this myself but I doubt I will.  