Modifiers... well modify the player animation.  
Since modifiers are client side only this API has a class called CommonModifer.  
It's constructor takes a ResourceLocation and a JsonObject for holding data.  
Take a look at this example:
<details><summary>For Java</summary>

```
    public static final ResourceLocation LENGTH_MODIFIER = new ResourceLocation("playeranimatorapi", "length");

    public static void playPlayerAnim(ServerLevel level, Player player, ResourceLocation anim, float desiredLength) {
        JsonObject json = new JsonObject();
        json.addProperty("desiredLength", desiredLength);
        PlayerAnimAPI.playPlayerAnim(level, player, anim, null, new ArrayList<>(){{add(new CommonModifier(LENGTH_MODIFIER, json));}}, true);
    } 
```
As you can see we made a CommonModifier with the ResourceLocation of the length modifier and put it's desiredLength value inside a new JsonObject.  
Take a look [here](https://github.com/ZigyTheBird/ZigysPlayerAnimatorAPI/blob/dev/common/src/main/java/zigy/playeranimatorapi/registry/AnimModifierRegistry.java) to see all available modifiers and see how you can register you own.  
If you have any questions about making an actual client sided modifier go bother KosmX about it [here](https://discord.com/invite/x22jkxRpsD).
</details>  

There is an example for commands in the dedicated examples section showing you how to use the mirror modifier. 
You can't pass in arguments for modifiers as of the time of writing so not all of them will be usable with commands.  
As of the time of writing the `playeranimatorapi:mirror` and `playeranimatorapi:mirroronalthand` are the only usable ones with commands, the latter mirroring the animation if the player has their left hand set and their main one.