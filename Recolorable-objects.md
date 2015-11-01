# Intro
Scenery that you made can be recolored just like the ingame items that are recolorable.

# Requirements
- Model
- [This](https://github.com/ParkitectNexus/CustomSceneryModTemplate/raw/master/256palette.tga) texture
- UV Mapping skills

# How to
When you've made your model, use the texture you just downloaded to map the colors to your model. If you don't know how to map uv's, please search tutorials for your own modeling program. 

In the bottom right of the texture you see 4 special colors. Those are the pixels you can map that are recolored ingame. The pixels are in the following order:

    Color 4 Color 3
    Color 2 Color 1

When you've mapped the colors, you still need to configure the [scenery.json](configuring-scenery.json) to let the mod know that you have recolorable parts in your model.