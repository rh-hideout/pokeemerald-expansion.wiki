From the original pokeemerald wiki:

Despite the persistent rumors about an incredibly strong third form of Mew hiding somewhere, it actually wasn't possible to catch it... OR WAS IT?
In this tutorial, we will add a new Pokémon species to the game.

# Changes
The main things that the Battle Engine Upgrade changes are listed here but also edited in the following wiki entry. When using the Battle Engine Upgrade, please follow this guide instead.
* Still Front Pics (_gMonStillFrontPic_YourPokemon[]_) have been removed.
* src/data/pokemon/cry_ids.h doesn't exist anymore

# Content
* [The Graphics](#the-graphics)
  * [1. Edit the sprites](#1-edit-the-sprites)
  * [2. Register the sprites](#2-register-the-sprites)
  * [3. Animate the sprites](#3-animate-the-sprites)
  * [4. Update the tables](#4-update-the-tables)
* [The Data](#the-data)
  * [1. Declare a species constant](#1-declare-a-species-constant)
  * [2. Devise a name](#2-devise-a-name)
  * [3. Define its Pokédex entry](#3-define-its-pokédex-entry)
  * [4. Define its base stats](#4-define-its-base-stats)
  * [5. Delimit the moveset](#5-delimit-the-moveset)
  * [6. Define its cry](#6-define-its-cry)
  * [7. Define the Evolutions](#7-define-the-evolutions)
  * [8. Easy Chat about your Pokémon](#8-easy-chat-about-your-pokémon)
  * [9. Make it appear!](#9-make-it-appear)
* [Appendix](#appendix)
  * [Available Battle Animations](#available-battle-animations)
  * [Pokémon ordered by height](#pokémon-ordered-by-height)
  * [Pokémon ordered by weight](#pokémon-ordered-by-weight)


# The Graphics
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
+extern const u32 gMonStillFrontPic_Mewthree[];
+extern const u8 gMonIcon_Mewthree[];
+extern const u8 gMonFootprint_Mewthree[];
 extern const u32 gMonPic_Egg[];
```

Now link the graphic files.
Edit [src/data/graphics/pokemon.h](../blob/master/src/data/graphics/pokemon.h):
```diff
 const u8 gMonFootprint_Chimecho[] = INCBIN_U8("graphics/pokemon/chimecho/footprint.1bpp");

+const u32 gMonStillFrontPic_Mewthree[] = INCBIN_U32("graphics/pokemon/mewthree/front.4bpp.lz");
+const u32 gMonPalette_Mewthree[] = INCBIN_U32("graphics/pokemon/mewthree/normal.gbapal.lz");
+const u32 gMonBackPic_Mewthree[] = INCBIN_U32("graphics/pokemon/mewthree/back.4bpp.lz");
+const u32 gMonShinyPalette_Mewthree[] = INCBIN_U32("graphics/pokemon/mewthree/shiny.gbapal.lz");
+const u8 gMonIcon_Mewthree[] = INCBIN_U8("graphics/pokemon/mewthree/icon.4bpp");
+const u8 gMonFootprint_Mewthree[] = INCBIN_U8("graphics/pokemon/mewthree/footprint.1bpp");

 const u32 gMonStillFrontPic_Egg[] = INCBIN_U32("graphics/pokemon/egg/front.4bpp.lz");
```

The animated front picture is still missing.
Edit [src/data/graphics/pokemon.h](../blob/master/src/data/graphics/pokemon.h):
```diff
 const u32 gMonFrontPic_Chimecho[] = INCBIN_U32("graphics/pokemon/chimecho/anim_front.4bpp.lz");
+const u32 gMonFrontPic_Mewthree[] = INCBIN_U32("graphics/pokemon/mewthree/anim_front.4bpp.lz");

 const u32 gMonFrontPic_Egg[] = INCBIN_U32("graphics/pokemon/egg/anim_front.4bpp.lz");
```

## 3. Animate the sprites
You can define the animation order, in which the sprites will be shown. The first number is the sprite index (so 0 or 1) and the second number is the number of frames the sprite will be visible.
Edit [src/data/pokemon_graphics/front_pic_anims.h](../blob/master/src/data/pokemon_graphics/front_pic_anims.h):
```diff
 ...
 static const union AnimCmd sAnim_CHIMECHO_1[] =
 {
     ANIMCMD_FRAME(0, 15),
     ...
     ANIMCMD_END,
 };

+static const union AnimCmd sAnim_MEWTHREE_1[] =
+{
+    ANIMCMD_FRAME(1, 30),
+    ANIMCMD_FRAME(0, 20),
+    ANIMCMD_END,
+};

 static const union AnimCmd sAnim_EGG_1[] =
 {
 ...
 
 static const union AnimCmd *const sAnims_CHIMECHO[] ={
     sAnim_GeneralFrame0,
     sAnim_CHIMECHO_1,
 };

+static const union AnimCmd *const sAnims_MEWTHREE[] ={
+    sAnim_GeneralFrame0,
+    sAnim_MEWTHREE_1,
+};

 static const union AnimCmd *const sAnims_EGG[] ={
     sAnim_GeneralFrame0,
     sAnim_EGG_1,
 };
 ...
 const union AnimCmd *const *const gMonFrontAnimsPtrTable[] =
 {
     ANIM_CMD(NONE),
     ANIM_CMD(BULBASAUR),
     ...
     ANIM_CMD(CHIMECHO),
+    ANIM_CMD(MEWTHREE),
     ANIM_CMD(EGG),
     ...
};
```

Because you are limited to two frames, there are already [predefined animations](#available-battle-animations), describing translations, rotations, scalings or color changes.
Edit [src/pokemon_animation.c](../blob/master/src/pokemon_animation.c):
```diff
 static const u8 sSpeciesToBackAnimSet[] =
 {
     [SPECIES_BULBASAUR] = BACK_ANIM_DIP_RIGHT_SIDE,
     ...
     [SPECIES_CHIMECHO] = BACK_ANIM_CONCAVE_DOWN_ARC_SWAY_LARGE,
+    [SPECIES_MEWTHREE] = BACK_ANIM_GROW_2,
 };
```

If you want your Pokémon to fly above the ground, you can add an entry to `gEnemyMonElevation`.
Edit [src/data/pokemon_graphics/enemy_mon_elevation.h](../blob/master/src/data/pokemon_graphics/enemy_mon_elevation.h):
```diff
 const u8 gEnemyMonElevation[NUM_SPECIES] =
 {
     [SPECIES_BUTTERFREE] = 8,
     ...
     [SPECIES_CHIMECHO] = 12,
+    [SPECIES_MEWTHREE] = 6,
 };
```

## 4. Update the tables
Edit [src/data/pokemon_graphics/front_pic_table.c](../blob/master/src/data/pokemon_graphics/front_pic_table.c):
```diff
 const struct CompressedSpriteSheet gMonFrontPicTable[] =
 {
     SPECIES_SPRITE(NONE, gMonFrontPic_CircledQuestionMark),
     SPECIES_SPRITE(BULBASAUR, gMonFrontPic_Bulbasaur),
     ...
     SPECIES_SPRITE(CHIMECHO, gMonFrontPic_Chimecho),
+    SPECIES_SPRITE(MEWTHREE, gMonFrontPic_Mewthree),
     SPECIES_SPRITE(EGG, gMonFrontPic_Egg),
     ...
};
```

Edit [src/data/pokemon_graphics/still_front_pic_table.c](../blob/master/src/data/pokemon_graphics/still_front_pic_table.c):
```diff
 const struct CompressedSpriteSheet gMonStillFrontPicTable[] =
 {
     SPECIES_SPRITE(NONE,          gMonStillFrontPic_CircledQuestionMark),
     SPECIES_SPRITE(BULBASAUR,     gMonStillFrontPic_Bulbasaur),
     ...
     SPECIES_SPRITE(CHIMECHO,      gMonStillFrontPic_Chimecho),
+    SPECIES_SPRITE(MEWTHREE,      gMonStillFrontPic_Mewthree),
     SPECIES_SPRITE(EGG,           gMonStillFrontPic_Egg),
     ...
 };
```

Edit [src/data/pokemon_graphics/front_pic_coordinates.h](../blob/master/src/data/pokemon_graphics/front_pic_coordinates.h):
```diff
 const struct MonCoords gMonFrontPicCoords[] =
 {
     ...
     [SPECIES_CHIMECHO] =
     {
         .size = 0x37,
         .y_offset = 0x06,
     },
+    [SPECIES_MEWTHREE] =
+    {
+        .size = 0x88,
+        .y_offset = 0x00,
+    },
     [SPECIES_EGG] =
     {
         .size = 0x33,
         .y_offset = 0x14,
     },
     ...
 };
```

Edit [src/data/pokemon_graphics/back_pic_table.h](../blob/master/src/data/pokemon_graphics/back_pic_table.h):
```diff
 const struct CompressedSpriteSheet gMonBackPicTable[] =
 {
     SPECIES_SPRITE(NONE, gMonBackPic_CircledQuestionMark),
     SPECIES_SPRITE(BULBASAUR, gMonBackPic_Bulbasaur),
     ...
     SPECIES_SPRITE(CHIMECHO, gMonBackPic_Chimecho),
+    SPECIES_SPRITE(MEWTHREE, gMonBackPic_Mewthree),
     SPECIES_SPRITE(EGG, gMonStillFrontPic_Egg),
     ...
};
```

Edit [src/data/pokemon_graphics/back_pic_coordinates.h](../blob/master/src/data/pokemon_graphics/back_pic_coordinates.h):
```diff
 const struct MonCoords gMonBackPicCoords[] =
 {
     ...
     [SPECIES_CHIMECHO] =
     {
         .size = 0x47,
         .y_offset = 0x07,
     },
+    [SPECIES_MEWTHREE] =
+    {
+        .size = 0x78,
+        .y_offset = 0x01,
+    },
     [SPECIES_EGG] =
     {
         .size = 0x36,
         .y_offset = 0x0a,
     },
     ...
 };
```

Edit [src/data/pokemon_graphics/footprint_table.h](../blob/master/src/data/pokemon_graphics/footprint_table.h):
```diff
 const u8 *const gMonFootprintTable[] =
 {
     [SPECIES_NONE] = gMonFootprint_Bulbasaur,
     [SPECIES_BULBASAUR] = gMonFootprint_Bulbasaur,
     ...
     [SPECIES_CHIMECHO] = gMonFootprint_Chimecho,
+    [SPECIES_MEWTHREE] = gMonFootprint_Mewthree,
     [SPECIES_EGG] = gMonFootprint_Bulbasaur,
 };
```

Edit [src/data/pokemon_graphics/palette_table.h](../blob/master/src/data/pokemon_graphics/palette_table.h):
```diff
 const struct CompressedSpritePalette gMonPaletteTable[] =
 {
    SPECIES_PAL(NONE, gMonPalette_CircledQuestionMark),
    SPECIES_PAL(BULBASAUR, gMonPalette_Bulbasaur),
    ...
    SPECIES_PAL(CHIMECHO, gMonPalette_Chimecho),
+   SPECIES_PAL(MEWTHREE, gMonPalette_Mewthree),
    SPECIES_PAL(EGG, gMonPalette_Egg),
    ...
};
```

Edit [src/data/pokemon_graphics/shiny_palette_table.h](../blob/master/src/data/pokemon_graphics/shiny_palette_table.h):
```diff
const struct CompressedSpritePalette gMonShinyPaletteTable[] =
{
     SPECIES_SHINY_PAL(NONE, gMonShinyPalette_CircledQuestionMark),
     SPECIES_SHINY_PAL(BULBASAUR, gMonShinyPalette_Bulbasaur),
     ...
     SPECIES_SHINY_PAL(CHIMECHO, gMonShinyPalette_Chimecho),
+    SPECIES_SHINY_PAL(MEWTHREE, gMonShinyPalette_Mewthree),
     SPECIES_SHINY_PAL(EGG, gMonPalette_Egg),
     ...
};
```

Edit [src/pokemon_icon.c](../blob/master/src/pokemon_icon.c):
```diff
 const u8 *const gMonIconTable[] =
 {
     [SPECIES_NONE] = gMonIcon_Bulbasaur,
     ...
     [SPECIES_CHIMECHO] = gMonIcon_Chimecho,
+    [SPECIES_MEWTHREE] = gMonIcon_Mewthree,
     [SPECIES_EGG] = gMonIcon_Egg,
     ...
     [SPECIES_UNOWN_QMARK] = gMonIcon_UnownQuestionMark,
 };

 const u8 gMonIconPaletteIndices[] =
 {
     [SPECIES_NONE] = 0,
     ...
     [SPECIES_CHIMECHO] = 0,
+    [SPECIES_MEWTHREE] = 2,
     [SPECIES_EGG] = 1,
     ...
     [SPECIES_UNOWN_QMARK] = 0,
 };
```
Here, you can choose between the three icon palettes 0, 1 and 2. Open some other icon files to find out which palette suits your icon best.

# The Data
Our plan is as simple as it is brilliant: clone Mewtwo... and make it even stronger!
## 1. Declare a species constant
Our first step towards creating a new digital lifeform is to define its own species constant.
Edit [include/constants/species.h](../blob/master/include/constants/species.h):
```diff
 #ifndef GUARD_CONSTANTS_SPECIES_H
 #define GUARD_CONSTANTS_SPECIES_H

 #define SPECIES_NONE 0
 #define SPECIES_BULBASAUR 1
 ...
 #define SPECIES_CHIMECHO 411
+#define SPECIES_MEWTHREE 412
-#define SPECIES_EGG 412
+#define SPECIES_EGG 413

-#define SPECIES_UNOWN_B 413
+#define SPECIES_UNOWN_B 414
 ...
-#define SPECIES_UNOWN_QMARK 439
+#define SPECIES_UNOWN_QMARK 440
```
Remember to increase the value of all species constants after Mewthree until SPECIES_UNOWN_QMARK by one.

## 2. Devise a name
This name will be displayed in the game. It may be different than the identifier of the species constant, especially when there are special characters involved.
Edit [src/data/text/species_names.h](../blob/master/src/data/text/species_names.h):
```diff
 const u8 gSpeciesNames[][POKEMON_NAME_LENGTH + 1] = {
     [SPECIES_NONE] = _("??????????"),
     [SPECIES_BULBASAUR] = _("BULBASAUR"),
     ... 
     [SPECIES_CHIMECHO] = _("CHIMECHO"),
+    [SPECIES_MEWTHREE] = _("MEWTHREE"),
 };
```
The `_()` underscore function doesn't really exist - it's a convention borrowed from GNU gettext to let `preproc` know this is text to be converted to the custom encoding used by the Gen 3 Pokemon games.

## 3. Define its Pokédex entry
First, we will need to add new index constants for its Pokédex entry. The index constants are divided into the Hoenn Pokédex, which contains all Pokémon native to the Hoenn region, and the national Pokédex containing all known Pokémon, which can be received after entering the hall of fame for the first time.
Edit [include/constants/species.h](../blob/master/include/constants/species.h):
```diff
 // National Dex Index Defines

 #define NATIONAL_DEX_NONE 0
 #define NATIONAL_DEX_BULBASAUR 1
 ...
 #define NATIONAL_DEX_CELEBI 251

-#define NATIONAL_DEX_OLD_UNOWN_B 387
+#define NATIONAL_DEX_OLD_UNOWN_B 388
 ...
-#define NATIONAL_DEX_OLD_UNOWN_Z 411
+#define NATIONAL_DEX_OLD_UNOWN_Z 412

 #define NATIONAL_DEX_TREECKO 252
 ...
 #define NATIONAL_DEX_DEOXYS 386
 #define NATIONAL_DEX_CHIMECHO 358
+#define NATIONAL_DEX_MEWTHREE 387
 
 // Hoenn Dex Index Defines
 #define HOENN_DEX_NONE 0
 #define HOENN_DEX_BULBASAUR 203
 ...
 #define HOENN_DEX_CELEBI 386
+#define HOENN_DEX_MEWTHREE 387
 
-#define HOENN_DEX_OLD_UNOWN_B 387
+#define HOENN_DEX_OLD_UNOWN_B 388
 ...
-#define HOENN_DEX_OLD_UNOWN_Z 411
+#define HOENN_DEX_OLD_UNOWN_Z 412
```

Edit [src/pokemon.c](../blob/master/src/pokemon.c):
```diff
 const u16 gSpeciesToHoennPokedexNum[NUM_SPECIES] = // Assigns all species to the Hoenn Dex Index (Summary No. for Hoenn Dex)
 {
     SPECIES_TO_HOENN(BULBASAUR),
     ...
     SPECIES_TO_HOENN(CHIMECHO),
+    SPECIES_TO_HOENN(MEWTHREE),
 };

 const u16 gSpeciesToNationalPokedexNum[NUM_SPECIES] = // Assigns all species to the National Dex Index (Summary No. for National Dex)
 {
     SPECIES_TO_NATIONAL(BULBASAUR),
     ...
+    SPECIES_TO_NATIONAL(MEWTHREE),
 };

 const u16 gHoennToNationalOrder[NUM_SPECIES] = // Assigns Hoenn Dex Pokémon (Using National Dex Index)
 {
     HOENN_TO_NATIONAL(TREECKO),
     ...
     HOENN_TO_NATIONAL(CELEBI),
+    HOENN_TO_NATIONAL(MEWTHREE),
     HOENN_TO_NATIONAL(OLD_UNOWN_B),
     ...
     HOENN_TO_NATIONAL(OLD_UNOWN_Z),
 };
 
 ...
 static const u8 sMonFrontAnimIdsTable[NUM_SPECIES - 1] =
 {
     [SPECIES_BULBASAUR - 1] = 0x06,
     ...
     [SPECIES_CHIMECHO - 1] = 0x1d,
+    [SPECIES_MEWTHREE - 1] = 0x09,
 };
```

Now we can define the actual text of the Pokédex entry.
Append to [src/data/pokemon/pokedex_text.h](../blob/master/src/data/pokemon/pokedex_text.h):
```c
const u8 gMewthreePokedexText[] = _(
    "The rumors became true.\n"
    "This is Mews final form.\n"
    "Its power level is over 9000.\n"
    "Has science gone too far?");
```

Finally, we will add the Pokédex entry for Mewthree and link the text to it.
Edit [src/data/pokemon/pokedex_entries.h](../blob/master/src/data/pokemon/pokedex_entries.h):
```diff
 const struct PokedexEntry gPokedexEntries[] =
 {
     ...
     [NATIONAL_DEX_DEOXYS] =
     {
         .categoryName = _("DNA"),
         .height = 17,
         .weight = 608,
         .description = gDeoxysPokedexText,
         .pokemonScale = 256,
         .pokemonOffset = 0,
         .trainerScale = 290,
         .trainerOffset = 2,
     },
    
+    [NATIONAL_DEX_MEWTHREE] =
+    {
+        .categoryName = _("NEW SPECIES"),
+        .height = 15,
+        .weight = 330,
+        .description = gMewthreePokedexText,
+        .pokemonScale = 256,
+        .pokemonOffset = 0,
+        .trainerScale = 290,
+        .trainerOffset = 2,
+    },
 };
```

The values `pokemonScale`, `pokemonOffset`, `trainerScale` and `trainerOffset` are used for the height comparison figure in the Pokédex. Height and weight are specified in meters and kilograms respectively, while the last digit is the first decimal place.
In Pokémon Emerald, you can sort the Pokédex by name, height or weight. Apparently, the Pokémon order is hardcoded in the game files and not calculated from their data. Therefore we have to include our new Pokémon species at the right places. While the correct position for the alphabetical order is easy to find, it can become quite tedious for height and weight. To find the right position for your Pokémon, you may look at the tables sorted by [height](#pokémon-ordered-by-height) and [weight](#pokémon-ordered-by-weight) respectively in the appendix.
Edit [src/data/pokemon/pokedex_orders.h](../blob/master/src/data/pokemon/pokedex_orders.h):
```diff
 const u16 gPokedexOrder_Alphabetical[] =
 {
     ...
     NATIONAL_DEX_MEW,
+    NATIONAL_DEX_MEWTHREE,
     NATIONAL_DEX_MEWTWO,
     ...
 };

 const u16 gPokedexOrder_Weight[] =
 {
     ...
     NATIONAL_DEX_CRAWDAUNT,
+    NATIONAL_DEX_MEWTHREE,
     NATIONAL_DEX_DUGTRIO,
     ...
 };
 
 const u16 gPokedexOrder_Height[] =
 {
     ...
     NATIONAL_DEX_XATU,
+    NATIONAL_DEX_MEWTHREE,
     NATIONAL_DEX_CRADILY,
     ...
 };
```

## 4. Define its base stats
Edit [src/data/pokemon/base_stats.h](../blob/master/src/data/pokemon/base_stats.h):
```diff
 const struct BaseStats gBaseStats[] =
 {
     [SPECIES_NONE] = {0},
     ...
+    [SPECIES_MEWTHREE] =
+    {
+       .baseHP        = 106,
+       .baseAttack    = 150,
+       .baseDefense   = 70,
+       .baseSpeed     = 140,
+       .baseSpAttack  = 194,
+       .baseSpDefense = 120,
+       .type1 = TYPE_PSYCHIC,
+       .type2 = TYPE_PSYCHIC,
+       .catchRate = 3,
+       .expYield = 255,
+       .evYield_HP        = 0,
+       .evYield_Attack    = 0,
+       .evYield_Defense   = 0,
+       .evYield_Speed     = 0,
+       .evYield_SpAttack  = 3,
+       .evYield_SpDefense = 0,
+       .item1 = ITEM_NONE,
+       .item2 = ITEM_NONE,
+       .genderRatio = MON_GENDERLESS,
+       .eggCycles = 120,
+       .friendship = 0,
+       .growthRate = GROWTH_SLOW,
+       .eggGroup1 = EGG_GROUP_UNDISCOVERED,
+       .eggGroup2 = EGG_GROUP_UNDISCOVERED,
+       .abilities = {ABILITY_INSOMNIA, ABILITY_NONE},
+       .safariZoneFleeRate = 0,
+       .bodyColor = BODY_COLOR_PURPLE,
+       .noFlip = FALSE,
+    },
 };
```
The `.` is the structure reference operator in C to refer to the member object of the structure BaseStats.
Notice how I also changed the ability to `ABILITY_INSOMNIA`, so our little monster doesn't even need to sleep anymore. You can find the abilities for example here [include/constants/abilities.h](../blob/master/include/constants/abilities.h) and here [src/data/text/abilities.h](../blob/master/src/data/text/abilities.h).

## 5. Delimit the moveset
Let's begin with the moves that can be learned by leveling up.
Append to [src/data/pokemon/level_up_learnsets.h](../blob/master/src/data/pokemon/level_up_learnsets.h):
```c
static const u16 sMewthreeLevelUpLearnset[] = {
    LEVEL_UP_MOVE( 1, MOVE_CONFUSION),
    LEVEL_UP_MOVE( 1, MOVE_DISABLE),
    LEVEL_UP_MOVE(11, MOVE_BARRIER),
    LEVEL_UP_MOVE(22, MOVE_SWIFT),
    LEVEL_UP_MOVE(33, MOVE_PSYCH_UP),
    LEVEL_UP_MOVE(44, MOVE_FUTURE_SIGHT),
    LEVEL_UP_MOVE(55, MOVE_MIST),
    LEVEL_UP_MOVE(66, MOVE_PSYCHIC),
    LEVEL_UP_MOVE(77, MOVE_AMNESIA),
    LEVEL_UP_MOVE(88, MOVE_RECOVER),
    LEVEL_UP_MOVE(99, MOVE_SAFEGUARD),
    LEVEL_UP_END
};
```

Again, we need to register the learnset.
Edit [src/data/pokemon/level_up_learnsets_pointers.h](../blob/master/src/data/pokemon/level_up_learnsets_pointers.h):
```diff
 const u16 *const gLevelUpLearnsets[NUM_SPECIES] =
 {
     [SPECIES_NONE] = sBulbasaurLevelUpLearnset,
     [SPECIES_BULBASAUR] = sBulbasaurLevelUpLearnset,
     ...
     [SPECIES_CHIMECHO] = sChimechoLevelUpLearnset,
+    [SPECIES_MEWTHREE] = sMewthreeLevelUpLearnset,
 };
```

Edit [src/data/pokemon/tmhm_learnsets.h](../blob/master/src/data/pokemon/tmhm_learnsets.h):
```diff
 const u32 gTMHMLearnsets[][2] =
 {
     [SPECIES_NONE]        = TMHM_LEARNSET(0),
     ...
     [SPECIES_CHIMECHO]    = TMHM_LEARNSET(TMHM(TM04_CALM_MIND)
                                         ...
                                         | TMHM(HM05_FLASH)),

+    [SPECIES_MEWTHREE]   = TMHM_LEARNSET(TMHM(TM01_FOCUS_PUNCH)
+                                        | TMHM(TM03_WATER_PULSE)
+                                        | TMHM(TM04_CALM_MIND)
+                                        | TMHM(TM06_TOXIC)
+                                        | TMHM(TM07_HAIL)
+                                        | TMHM(TM08_BULK_UP)
+                                        | TMHM(TM10_HIDDEN_POWER)
+                                        | TMHM(TM11_SUNNY_DAY)
+                                        | TMHM(TM12_TAUNT)
+                                        | TMHM(TM13_ICE_BEAM)
+                                        | TMHM(TM14_BLIZZARD)
+                                        | TMHM(TM15_HYPER_BEAM)
+                                        | TMHM(TM16_LIGHT_SCREEN)
+                                        | TMHM(TM17_PROTECT)
+                                        | TMHM(TM18_RAIN_DANCE)
+                                        | TMHM(TM20_SAFEGUARD)
+                                        | TMHM(TM21_FRUSTRATION)
+                                        | TMHM(TM22_SOLARBEAM)
+                                        | TMHM(TM23_IRON_TAIL)
+                                        | TMHM(TM24_THUNDERBOLT)
+                                        | TMHM(TM25_THUNDER)
+                                        | TMHM(TM26_EARTHQUAKE)
+                                        | TMHM(TM27_RETURN)
+                                        | TMHM(TM29_PSYCHIC)
+                                        | TMHM(TM30_SHADOW_BALL)
+                                        | TMHM(TM31_BRICK_BREAK)
+                                        | TMHM(TM32_DOUBLE_TEAM)
+                                        | TMHM(TM33_REFLECT)
+                                        | TMHM(TM34_SHOCK_WAVE)
+                                        | TMHM(TM35_FLAMETHROWER)
+                                        | TMHM(TM37_SANDSTORM)
+                                        | TMHM(TM38_FIRE_BLAST)
+                                        | TMHM(TM39_ROCK_TOMB)
+                                        | TMHM(TM40_AERIAL_ACE)
+                                        | TMHM(TM41_TORMENT)
+                                        | TMHM(TM42_FACADE)
+                                        | TMHM(TM43_SECRET_POWER)
+                                        | TMHM(TM44_REST)
+                                        | TMHM(TM48_SKILL_SWAP)
+                                        | TMHM(TM49_SNATCH)
+                                        | TMHM(HM04_STRENGTH)
+                                        | TMHM(HM05_FLASH)
+                                        | TMHM(HM06_ROCK_SMASH)),
 };
```

Edit [src/data/pokemon/tutor_learnsets.h](../blob/master/src/data/pokemon/tutor_learnsets.h):
```diff
 static const u32 sTutorLearnsets[] =
 {
     [SPECIES_NONE]             = TUTOR_LEARNSET(0),
     ...
     [SPECIES_CHIMECHO]         = TUTOR_LEARNSET(TUTOR(MOVE_DOUBLE_EDGE)
                                               ...
                                               | TUTOR(MOVE_DEFENSE_CURL)),
     
+    [SPECIES_MEWTHREE]           = TUTOR_LEARNSET(TUTOR(MOVE_MEGA_PUNCH)
+                                              | TUTOR(MOVE_MEGA_KICK)
+                                              | TUTOR(MOVE_BODY_SLAM)
+                                              | TUTOR(MOVE_DOUBLE_EDGE)
+                                              | TUTOR(MOVE_COUNTER)
+                                              | TUTOR(MOVE_SEISMIC_TOSS)
+                                              | TUTOR(MOVE_MIMIC)
+                                              | TUTOR(MOVE_METRONOME)
+                                              | TUTOR(MOVE_DREAM_EATER)
+                                              | TUTOR(MOVE_THUNDER_WAVE)
+                                              | TUTOR(MOVE_SUBSTITUTE)
+                                              | TUTOR(MOVE_DYNAMIC_PUNCH)
+                                              | TUTOR(MOVE_PSYCH_UP)
+                                              | TUTOR(MOVE_SNORE)
+                                              | TUTOR(MOVE_ICY_WIND)
+                                              | TUTOR(MOVE_ENDURE)
+                                              | TUTOR(MOVE_MUD_SLAP)
+                                              | TUTOR(MOVE_ICE_PUNCH)
+                                              | TUTOR(MOVE_SWAGGER)
+                                              | TUTOR(MOVE_SLEEP_TALK)
+                                              | TUTOR(MOVE_SWIFT)
+                                              | TUTOR(MOVE_THUNDER_PUNCH)
+                                              | TUTOR(MOVE_FIRE_PUNCH)),
 };
```

If you want to create a Pokémon which can breed, you will need to edit [src/data/pokemon/egg_moves.h](../blob/master/src/data/pokemon/egg_moves.h).

## 6. Define its cry
 In [sound/direct_sound_data.inc](../blob/master/sound/direct_sound_data.inc).
```diff
	.align 2
   Cry_Chimecho::
	.incbin "sound/direct_sound_samples/cries/chimecho.bin"

+ 	.align 2
+  Cry_Mewthree::
+	.incbin "sound/direct_sound_samples/cries/mewthree.bin"
```
And linking it in [sound/cry_tables.inc](../blob/master/sound/cry_tables.inc). cry2 in particular is for reversed cries for moves like Growl
```diff
...
	cry Cry_Latios  @ 869EEF4
	cry Cry_Jirachi  @ 869EF00
	cry Cry_Deoxys  @ 869EF0C
	cry Cry_Chimecho  @ 869EF18
+       cry Cry_Mewthree  @ 869EF18
...
	cry2 Cry_Latios  @ 86A0124
	cry2 Cry_Jirachi  @ 86A0130
	cry2 Cry_Deoxys  @ 86A013C
	cry2 Cry_Chimecho  @ 86A0148
+       cry2 Cry_Mewthree  @ 86A0148

```

And finally, edit [src/data/pokemon/cry_ids.h](../blob/master/src/data/pokemon/cry_ids.h):
```diff
 const u16 gSpeciesIdToCryId[] =
 {
     [SPECIES_TREECKO - 277] = 273,
     ...
     [SPECIES_CHIMECHO - 277] = 387,
+    [SPECIES_MEWTHREE - 277] = 388,
 };
```

Mon cries are 10512Hz. Make sure to put the aif file in the directory [sound/direct_sound_samples/cries](../blob/master/sound/direct_sound_samples/cries)

Higher frequencies may be ruined by compression. To have the cries uncompressed, follow [this](https://github.com/ShinyDragonHunter/pokefirereddx/commit/71ba1c193082817afbed9a8a0ba1d123fffb6f36#diff-e1823f56db7c2344fb9ee843e3c42797f72fa1e108e13a7080018e1db545322eR116) , then clear out the old sound bins

## 7. Define the Evolutions
We want Mewthree to evolve from Mewtwo by reaching level 100.
Edit [src/data/pokemon/evolution.h](../blob/master/src/data/pokemon/evolution.h):
```diff
     [SPECIES_METANG]     = {{EVO_LEVEL, 45, SPECIES_METAGROSS}},
+    [SPECIES_MEWTWO]     = {{EVO_LEVEL, 100, SPECIES_MEWTHREE}},
 };
```

## 8. Easy Chat about your Pokémon
Edit [src/data/easy_chat/easy_chat_words_by_letter.h](../blob/master/src/data/easy_chat/easy_chat_words_by_letter.h):
```diff
 const u16 gEasyChatWordsByLetter_M[] = {
     EC_MOVE2(MACH_PUNCH),
     ...
     EC_POKEMON2(MEW),
+    EC_POKEMON2(MEWTHREE),
     EC_POKEMON2(MEWTWO),
     ...
     EC_WORD_MYSTERY,
 };
```

## 9. Make it appear!
Now Mewthree really does slumber in the games code - but we won't know until we make him appear somewhere! The legend tells that Mewthree is hiding somewhere in Petalburg Woods...
Edit [src/data/wild_encounters.json](../blob/master/src/data/wild_encounters.json):
```diff
         {
           "map": "MAP_PETALBURG_WOODS",
           "base_label": "gPetalburgWoods",
           "land_mons": {
             "encounter_rate": 20,
             "mons": [
               {
                 "min_level": 5,
                 "max_level": 5,
                 "species": "SPECIES_POOCHYENA"
               },
               {
                 "min_level": 5,
                 "max_level": 5,
                 "species": "SPECIES_WURMPLE"
               },
               {
                 "min_level": 5,
                 "max_level": 5,
                 "species": "SPECIES_SHROOMISH"
               },
               {
-                "min_level": 6,
-                "max_level": 6,
-                "species": "SPECIES_POOCHYENA"
+                "min_level": 5,
+                "max_level": 5,
+                "species": "SPECIES_MEWTHREE"
               },
               ...
        }
```

Congratulations, you have created your own personal pocket monster! You may call yourself a mad scientist now.