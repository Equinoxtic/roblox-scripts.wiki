## PostProcessingLoader

* PostProcessingLoader is a simple and lightweight [``LocalScript``](https://create.roblox.com/docs/reference/engine/classes/LocalScript) that can be used to load and configure [``Post-Processing Effects``](https://create.roblox.com/docs/environment/post-processing-effects#adding-post-processing-effects).
* To get this up and running, you just need to put this in your [``StarterPlayerScripts``](https://create.roblox.com/docs/reference/engine/classes/StarterPlayerScripts)

```
...
|- StarterPlayer/
|  |- StarterCharacterScripts/
|  |- StarterPlayerScripts/
|  |  |- PostProcessLoader.lua
...
```

* By default, the effects should load once putting it on [``StarterPlayerScripts``](https://create.roblox.com/docs/reference/engine/classes/StarterPlayerScripts).
* To configure, open the script and go down to where it says ``POST_PROCESSING_SETTINGS``, from there you will see various properties of different effects such as [``Bloom``](https://create.roblox.com/docs/reference/engine/classes/BloomEffect), [``Blur``](https://create.roblox.com/docs/reference/engine/classes/BlurEffect), [``ColorCorrection``](https://create.roblox.com/docs/reference/engine/classes/ColorCorrectionEffect), [``DepthOfField``](https://create.roblox.com/docs/reference/engine/classes/DepthOfFieldEffect), and [``SunRays``](https://create.roblox.com/docs/reference/engine/classes/SunRaysEffect)

```lua
...
local POST_PROCESSING_SETTINGS = {
    
    -- Bloom Properties.
    
    ["BloomEffect"] = {
        ["Intensity"] = 0.95,
        ["Size"] = 24,
        ["Threshold"] = 0.815,
        ["Enabled"] = true
    },
    
    
    -- Blur Properties.
    
    ["BlurEffect"] = {
        ["Size"] = 2,
        ["Enabled"] = true
    },
    
    
    -- Color Correction Properties.
    
    ["ColorCorrectionEffect"] = {
        ["Brightness"] = 0,
        ["Contrast"] = 0.05,
        ["Saturation"] = -0.025,
        ["TintColor"] = Color3.fromRGB(255, 255, 255),
        ["Enabled"] = true
    },
    
    
    -- Depth Of Field (DOF) Properties.
    
    ["DepthOfFieldEffect"] = {
        ["FarIntensity"] = 0.75,
        ["FocusDistance"] = 0.05,
        ["InFocusRadius"] = 10,
        ["NearIntensity"] = 0.75,
        ["Enabled"] = true
    },
    
    
    -- SunRays Properties.
    
    ["SunRaysEffect"] = {
        ["Intensity"] = 0.25,
        ["Spread"] = 1,
        ["Enabled"] = true
    }
    
}
...
```

* Most effects are obvious and need no explanation, some may be unknown, so in that case refer to the ROBLOX Documentation for these effects:
    + [``BloomEffect``](https://create.roblox.com/docs/reference/engine/classes/BloomEffect)
    + [``BlurEffect``](https://create.roblox.com/docs/reference/engine/classes/BlurEffect)
    + [``ColorCorrectionEffect``](https://create.roblox.com/docs/reference/engine/classes/ColorCorrectionEffect)
    + [``DepthOfFieldEffect``](https://create.roblox.com/docs/reference/engine/classes/DepthOfFieldEffect)
    + [``SunRaysEffect``](https://create.roblox.com/docs/reference/engine/classes/SunRaysEffect)
