## Play a simple wave animation
<details><summary>Java</summary> 
<pre>
    public static final ResourceLocation wave = new ResourceLocation("playeranimatorapi", "wave");
    
<br>
    public static void example(ServerLevel level, Player player) {
        PlayerAnimAPI.playPlayerAnim(level, player, wave);
    }
</br>
</pre>
</details>
<details>
<summary>Command</summary>
<pre>
/playPlayerAnimation @p playeranimatorapi:wave
</pre>
</details>

## PlayerParts showcase disabling left arm
You can see vanilla animations apply to the left arm too!
<details><summary>Java</summary> 
<pre>
    public static final ResourceLocation wave = new ResourceLocation("playeranimatorapi", "wave");
    public static final PlayerParts partsWithoutLeftArm() {
        PlayerParts part = new PlayerParts();
        part.leftArm.setEnabled(false);
        return part;
    }

<br>
    public static void example(ServerLevel level, Player player) {
        PlayerAnimAPI.playPlayerAnim(level, player, wave, partsWithoutLeftArm(), null, false);
    }
<br>
</pre>
</details>
<details>
<summary>Command</summary>
<pre>
/playPlayerAnimation @p playeranimatorapi:wave -1 -1 false false "axq5j8jrytibv8jj" null
</pre>
</details>

## Mirror modifier
You can see the wave animation now applies to the right arm instead of the left arm.
<details><summary>Java</summary> 
<pre>
    public static final ResourceLocation wave = new ResourceLocation("playeranimatorapi", "wave");  
    public static final ResourceLocation MIRROR = new ResourceLocation("player-animator", "mirror");  
    public static final List<CommonModifier> MODIFIERS = new ArrayList<>(){{add(new CommonModifier(MIRROR, null));}};
<br>
    public static void example(ServerLevel level, Player player) {
        PlayerAnimAPI.playPlayerAnim(level, player, wave, null, MODIFIERS, false);
    }
<br>
</pre>
</details>
<details>
<summary>Command</summary>
<pre>
/playPlayerAnimation @p playeranimatorapi:wave -1 -1 false false null "player-animator:mirror"
</pre>
</details>

## Make camera use the rotation and movement from the animation.
This one contains two examples to see both the rotation and the movement of the camera affected.
<details><summary>Java</summary> 
<pre>
    public static final ResourceLocation posboundtest = new ResourceLocation("playeranimatorapi", "posboundtest");  
    public static final ResourceLocation geckoaxischecky = new ResourceLocation("playeranimatorapi", "geckoaxischecky");  
    public static final ResourceLocation HEADPOSBOUNDCAMERA = new ResourceLocation("playeranimatorAPI", "headposboundcamera");  
    public static final ResourceLocation HEADROTBOUNDCAMERA = new ResourceLocation("playeranimatorAPI", "headrotboundcamera"); 
    public static final List<CommonModifier> MODIFIERS = new ArrayList<>(){{add(new CommonModifier(HEADPOSBOUNDCAMERA, null)); add(new CommonModifier(HEADROTBOUNDCAMERA, null));}};
<br>
    public static void example(ServerLevel level, Player player) {
        PlayerAnimAPI.playPlayerAnim(level, player, posboundtest, null, MODIFIERS, false);
    }

    public static void example2(ServerLevel level, Player player) {
        PlayerAnimAPI.playPlayerAnim(level, player, geckoaxischecky, null, MODIFIERS, false);
    }
<br>
</pre>
</details>
<details>
<summary>Command</summary>
<pre>
/playPlayerAnimation @p playeranimatorapi:posboundtest -1 -1 false false null "playeranimatorapi:headposboundcamera;playeranimatorapi:headposboundcamera"  
/playPlayerAnimation @p playeranimatorapi:geckoaxischecky -1 -1 false false null "playeranimatorapi:headposboundcamera;playeranimatorapi:headposboundcamera"
</pre>
</details>