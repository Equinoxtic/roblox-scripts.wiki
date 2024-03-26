## PostProcessingLoader

* PostProcessingLoader is a simple and lightweight [``Module (ModuleScript)``](https://create.roblox.com/docs/reference/engine/classes/ModuleScript) that can be used to load and configure [``Post-Processing Effects``](https://create.roblox.com/docs/environment/post-processing-effects#adding-post-processing-effects).
* To get this up and running, you just need to put this in your [``ReplicatedStorage``](https://create.roblox.com/docs/reference/engine/classes/ReplicatedStorage)

```.txt
...
|- ReplicatedStorage/
|  |- PostProcessLoader
...
```

* After this you need to put it on [``StarterPlayer/StarterPlayerScripts``](https://create.roblox.com/docs/reference/engine/classes/StarterPlayerScripts) and create a [``LocalScript``](https://create.roblox.com/docs/reference/engine/classes/LocalScript) (Said LocalScript can have any name. It's advised that you make it something related to the ``PostProcessLoader`` module. ``[example: ClientPostProcessing]``).

```.txt
...
|- StarterPlayer/
|  |- StarterCharacterScripts/
|  |  |- ...
|  |- StarterPlayerScripts/
|  |  |- LocalScript
...
```

* In your LocalScript, you will need to paste this code in. This is the overview of this code:
   + Load and require the ``PostProcessLoader`` ModuleScript.
   + Use function ``PostProcessLoader.loadPostProcessingEffects()`` to load the effects.
   + Use function ``PostProcessLoader.loadPostProcessingSettings()`` to load the settings for the effects.

```.lua
--[[

    IMPORTANT: Put this LocalScript in StarterPlayerScripts.

]]


-- Require the module.

local PostProcessLoader = require(game:GetService("ReplicatedStorage").Client:FindFirstChild("PostProcessLoader"))


-- Load the effects to create the instances.

PostProcessLoader.loadPostProcessingEffects()


-- Load each effects' settings.

PostProcessLoader.loadPostProcessingSettings()

```

* To configure the effects, open the ``PostProcessLoader`` module and go down to where it says ``POST_PROCESSING_SETTINGS``, from there you will see various properties of different effects such as [``Bloom``](https://create.roblox.com/docs/reference/engine/classes/BloomEffect), [``Blur``](https://create.roblox.com/docs/reference/engine/classes/BlurEffect), [``ColorCorrection``](https://create.roblox.com/docs/reference/engine/classes/ColorCorrectionEffect), [``DepthOfField``](https://create.roblox.com/docs/reference/engine/classes/DepthOfFieldEffect), and [``SunRays``](https://create.roblox.com/docs/reference/engine/classes/SunRaysEffect). Here's an overview of the ``POST_PROCESSING_SETTINGS``:

```.lua
...
POST_PROCESSING_SETTINGS = {

    -- Bloom Properties.

    ["BloomEffect"] = { -- BloomEffect Documentation: https://create.roblox.com/docs/reference/engine/classes/BloomEffect
        
        ["Intensity"] = 0.95, -- Determines the additive blending intensity.
        ["Size"] = 24, -- Determines the radius of the bloom in pixels.
        ["Threshold"] = 0.815, -- Determines how bright a color must be before it blooms.
        ["Enabled"] = true -- Toggles whether or not the PostEffect is enabled.
        
    },


    -- Blur Properties.

    ["BlurEffect"] = { -- BlurEffect Documentation: https://create.roblox.com/docs/reference/engine/classes/BlurEffect
        
        ["Size"] = 2, -- Determines the blur radius.
        ["Enabled"] = true -- Toggles whether or not the PostEffect is enabled.
        
    },


    -- Color Correction Properties.

    ["ColorCorrectionEffect"] = { -- ColorCorrectionEffect Documentation: https://create.roblox.com/docs/reference/engine/classes/ColorCorrectionEffect
        
        ["Brightness"] = 0, -- Determines by how much the brightness of pixel colors will be shifted.
        ["Contrast"] = 0.05, -- Determines the change in separation between the dark and light colors.
        ["Saturation"] = -0.025, -- Determines the change in intensity of colors.
        ["TintColor"] = Color3.fromRGB(255, 255, 255), -- Determines by how much the RGB channels of pixels are scaled.
        ["Enabled"] = true -- Toggles whether or not the PostEffect is enabled.
        
    },


    -- Depth Of Field (DOF) Properties.

    ["DepthOfFieldEffect"] = { -- DepthOfFieldEffect Documentation: https://create.roblox.com/docs/reference/engine/classes/DepthOfFieldEffect
        
        ["FarIntensity"] = 0.75, -- Intensity of the far field blur.
        ["FocusDistance"] = 0.05, -- Distance away from the camera where objects are in focus.
        ["InFocusRadius"] = 10, -- Controls the distance away from the FocusDistance where no blur is applied.
        ["NearIntensity"] = 0.75, -- Intensity of the near field blur.
        ["Enabled"] = true -- Toggles whether or not the PostEffect is enabled.
        
    },


    -- SunRays Properties.

    ["SunRaysEffect"] = { -- SunRaysEffect Documentation: https://create.roblox.com/docs/reference/engine/classes/SunRaysEffect
        
        ["Intensity"] = 0.25, -- Determines the opacity of the sun rays.
        ["Spread"] = 1, -- Determines how wide the sun rays will spread out.
        ["Enabled"] = true -- Toggles whether or not the PostEffect is enabled.
        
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
