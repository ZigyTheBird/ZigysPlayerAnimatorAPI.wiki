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
/playPlayerAnimation @s playeranimatorapi:wave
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
/playPlayerAnimation @s playeranimatorapi:wave -1 -1 false false "axq5j8jrytibv8jj" null
</pre>
</details>