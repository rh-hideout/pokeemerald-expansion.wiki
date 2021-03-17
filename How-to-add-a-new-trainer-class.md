# Content
* [Quick Summary](#quick-summary)
* [The Graphics](#the-graphics)
  * [1. Edit the sprites](#1-edit-the-sprites)
  * [2. Register the sprites](#2-register-the-sprites)

# Quick Summary
If you've done this before and just need a quick lookup, here's what files you need:


# The Graphics
We will start with a graphic that we want to use for our new trainer class. Unlike with adding Pokémon, the trainer sprites aren't sorted in individual folders, but rather in one folder:
[graphics/trainers/front_pics](../blob/master/graphics/trainers/front_pics):

We will start by copying the folder containing the sprites for Mewtwo and rename it to `mewthree` (pretty meta huh?):
```sh
cp -r graphics/pokemon/mewtwo graphics/pokemon/mewthree
```
## 1. Edit the sprites
Let's edit the sprites. Start your favourite image editor (I have used GIMP) and change `anim_front.png`, `front.png` and `back.png` to meet your expectations.
__Make sure that you are using the indexed mode and you have limited yourself to 14 colors!__
Put the RGB values of your colors into `normal.pal` between the first and the last color and the RGB values for the shiny version into `shiny.pal`.
Edit `footprint.png` using two colors in indexed mode, black and white.
Finally, edit `icon.png`. Notice, that the icon will use one of three predefined palettes instead of `normal.pal`.

## 2. Register the sprites
Sadly, just putting the image files into the graphics folder is not enough. To use the sprites we have to register them, which is kind of tedious. First, create constants for the file paths.
Edit [include/graphics.h](../blob/master/include/graphics.h):
```diff
 extern const u8 gMonFootprint_Chimecho[];
+extern const u32 gMonFrontPic_Mewthree[];
+extern const u32 gMonPalette_Mewthree[];
+extern const u32 gMonBackPic_Mewthree[];
+extern const u32 gMonShinyPalette_Mewthree[];
+extern const u8 gMonIcon_Mewthree[];
+extern const u8 gMonFootprint_Mewthree[];
 extern const u32 gMonPic_Egg[];
```

Now link the graphic files.
Edit [src/data/graphics/pokemon.h](../blob/master/src/data/graphics/pokemon.h):
```diff
const u32 gMonFrontPic_CalyrexShadowRider[] = INCBIN_U32("graphics/pokemon/calyrex/shadow_rider/front.4bpp.lz");

+const u32 gMonFrontPic_Mewthree[] = INCBIN_U32("graphics/pokemon/mewthree/anim_front.4bpp.lz");
+const u32 gMonPalette_Mewthree[] = INCBIN_U32("graphics/pokemon/mewthree/normal.gbapal.lz");
+const u32 gMonBackPic_Mewthree[] = INCBIN_U32("graphics/pokemon/mewthree/back.4bpp.lz");
+const u32 gMonShinyPalette_Mewthree[] = INCBIN_U32("graphics/pokemon/mewthree/shiny.gbapal.lz");
+const u8 gMonIcon_Mewthree[] = INCBIN_U8("graphics/pokemon/mewthree/icon.4bpp");
+const u8 gMonFootprint_Mewthree[] = INCBIN_U8("graphics/pokemon/mewthree/footprint.1bpp");

 const u32 gMonFrontPic_Egg[] = INCBIN_U32("graphics/pokemon/egg/front.4bpp.lz");
```
Please note that Calyrex, the Pokémon that should be above your insertion, imports _front.4bpp.lz_ as its front pic, because he doesn't animate and therefor doesn't need two frames. If your Pokémon is supposed to be animated though, use the _anim_front_ file and not the _front_ file.
