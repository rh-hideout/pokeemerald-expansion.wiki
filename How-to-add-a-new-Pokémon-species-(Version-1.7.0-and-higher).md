This is a modified version of [the original tutorial about adding new Pokémon species available in Pokeemerald's wiki](https://github.com/pret/pokeemerald/wiki/How-to-add-a-new-Pokémon-species).

Despite the persistent rumors about an incredibly strong third form of Mew hiding somewhere, it actually wasn't possible to catch it... OR WAS IT?
In this tutorial, we will add a new Pokémon species to the game.

## IMPORTANT: This tutorial is a work in progress.
## IMPORTANT 2: This tutorial applies to Version 1.7.0 and higher lower. Go [here](How-to-add-a-new-Pokémon-species-(Version-1.6.2-and-lower)) for lower versions.

# Changes compared to vanilla
The main things that the Expansion changes are listed here.
* Still Front Pics *(`gMonStillFrontPic_YourPokemon`)* and by extension `src/anim_mon_front_pics.c` have been removed.
* `src/data/pokemon/cry_ids.h` doesn't exist anymore.
* You have 6 icon palettes available instead of the base 3.
* Most tables that use `SPECIES_x` as indexes have been moved to `gSpeciesInfo`.

# Content
* [Useful resources](#useful-resources)
* [The Data - Part 1](#the-data---part-1)
  * [1. Declare a species constant](#1-Declare-a-species-constant)
  * [2. `SpeciesInfo`'s structure](#2-speciesinfos-structure)
  * [3. Define its basic species information](#3-define-its-basic-species-information)

# Useful resources
You can open a sprite debug menu by pressing `Select` in a Pokémon's summary screen outside of battle.

![mGBA_6WOo1TSlsn](https://github.com/rh-hideout/pokeemerald-expansion/assets/2904965/0c625cd8-8f89-4bc8-a285-b10a420a8f6d)


# The Data - Part 1

Our plan is as simple as it is brilliant: clone Mewtwo... and make it even stronger!

## 1. Declare a species constant

Our first step towards creating a new digital lifeform is to define its own species constant.

Edit [include/constants/species.h](../blob/master/include/constants/species.h):

```diff
 #define SPECIES_NONE                                    0
 #define SPECIES_BULBASAUR                               1
 ...
 #define SPECIES_EEVEE_PARTNER                           PLACEHOLDER_START + 54
+#define SPECIES_MEWTHREE                                PLACEHOLDER_START + 55

-#define GIGANTAMAX_START                                SPECIES_EEVEE_PARTNER
+#define GIGANTAMAX_START                                SPECIES_MEWTHREE

 // Gigantamax Forms
 #define SPECIES_VENUSAUR_GIGANTAMAX                     GIGANTAMAX_START + 1
```
This number is stored in a Pokémon's save structure. These should generally never change, otherwise your saved Pokémon species will change as well.

We add this before Gigantamax forms because they're temporary forms that shouldn't normally be saved into a Pokémon's save structure.

Now, let's see how it looks in-game!

![image](https://github.com/rh-hideout/pokeemerald-expansion/assets/2904965/dc15b0ba-a4bd-4f4e-9658-2dff73a11f79)

Hmmm, something's not right...

Oh, I know! We need to add the rest of the data! Normally, the vanilla game would crash if we try to look up anything about Mewthree in this state, but the expansion defaults all of its data to `SPECIES_NONE`.

Now, let's see what needs to be done.

## 2. `SpeciesInfo`'s structure
Now, to better understand Mewtwo, we also need to understand Mew. Let's look at its data.
```diff
    [SPECIES_MEW] =
    {
        .baseHP        = 100,
        .baseAttack    = 100,
        .baseDefense   = 100,
        .baseSpeed     = 100,
        .baseSpAttack  = 100,
        .baseSpDefense = 100,
        .types = { TYPE_PSYCHIC, TYPE_PSYCHIC },
        .catchRate = 45,
    #if P_UPDATED_EXP_YIELDS >= GEN_8
        .expYield = 300,
    #elif P_UPDATED_EXP_YIELDS >= GEN_5
        .expYield = 270,
    #else
        .expYield = 64,
    #endif
        .evYield_HP = 3,
        .itemCommon = ITEM_LUM_BERRY,
        .itemRare = ITEM_LUM_BERRY,
        .genderRatio = MON_GENDERLESS,
        .eggCycles = 120,
        .friendship = 100,
        .growthRate = GROWTH_MEDIUM_SLOW,
        .eggGroups = { EGG_GROUP_NO_EGGS_DISCOVERED, EGG_GROUP_NO_EGGS_DISCOVERED },
        .abilities = { ABILITY_SYNCHRONIZE, ABILITY_NONE },
        .bodyColor = BODY_COLOR_PINK,
        .isMythical = TRUE,
        .speciesName = _("Mew"),
        .cryId = CRY_MEW,
        .natDexNum = NATIONAL_DEX_MEW,
        .categoryName = _("New Species"),
        .height = 4,
        .weight = 40,
        .description = COMPOUND_STRING(
            "A Mew is said to possess the genes of all\n"
            "Pokémon. It is capable of making itself\n"
            "invisible at will, so it entirely avoids\n"
            "notice even if it approaches people."),
        .pokemonScale = 457,
        .pokemonOffset = -2,
        .trainerScale = 256,
        .trainerOffset = 0,
        FRONT_PIC(Mew, 64, 48),
        .frontPicYOffset = 9,
        .frontAnimFrames = sAnims_Mew,
        .frontAnimId = ANIM_ZIGZAG_SLOW,
        .enemyMonElevation = 11,
        BACK_PIC(Mew, 64, 64),
        .backPicYOffset = 0,
        .backAnimId = BACK_ANIM_CONCAVE_ARC_SMALL,
        PALETTES(Mew),
        ICON(Mew, 0),
        FOOTPRINT(Mew)
        LEARNSETS(Mew),
    },
```

That's a lot of stuff! But don't worry, we'll go through it step by step throught the tutorial
(and miles better than having this same data through 20+ files like it used to be).

We'll start by adding the self-explanatory data that's also present in pret's vanilla structure:

## 3. Define its basic species information
Edit [src/data/pokemon/species_info.h](../blob/master/src/data/pokemon/species_info.h):
```diff
 const struct SpeciesInfo gSpeciesInfo[] =
 {
     [SPECIES_NONE] = {0},
     ...

     [SPECIES_EGG] =
     {
         FRONT_PIC(Egg, 24, 24),
         .frontPicYOffset = 20,
         .backPic = gMonFrontPic_Egg,
         .backPicSize = MON_COORDS_SIZE(24, 24),
         .backPicYOffset = 20,
         .palette = gMonPalette_Egg,
         .shinyPalette = gMonPalette_Egg,
         ICON(Egg, 1),
     },

+    [SPECIES_MEWTHREE] =
+    { 
+       .baseHP        = 106,
+       .baseAttack    = 150,
+       .baseDefense   = 70,
+       .baseSpeed     = 140,
+       .baseSpAttack  = 194,
+       .baseSpDefense = 120,
+       .types = { TYPE_PSYCHIC, TYPE_PSYCHIC },
+       .catchRate = 3,
+       .expYield = 255,
+       .evYield_SpAttack  = 3,
+       .genderRatio = MON_GENDERLESS,
+       .eggCycles = 120,
+       .friendship = 0,
+       .growthRate = GROWTH_SLOW,
+       .eggGroups = { EGG_GROUP_NO_EGGS_DISCOVERED, EGG_GROUP_NO_EGGS_DISCOVERED },
+       .abilities = { ABILITY_INSOMNIA, ABILITY_NONE, ABILITY_NONE },
+       .bodyColor = BODY_COLOR_PURPLE,
+    },
 };
```

The `.` is the structure reference operator in C to refer to the member object of the structure SpeciesInfo.

- `baseHP`, `baseAttack`, `baseDefense`, `baseSpeed`, `baseSpAttack` and `baseSpDefense` are the base stats. They can't go higher than 255.
- You may be confused as to why `types` has `TYPE_PSYCHIC` twice. This is because the way the game determines single-type mon is to define both types the same.
    - If we don't, it defaults to Normal due to it being the first type defined.
- `catchRate` is how likely it is to catch a Pokémon, the lower the value, the harder it is to catch. Legendaries generally have a catch rate of 3, so we put that here.
- `expYield` is the base amount of experience that a Pokémon gives when defeated/caught. In vanilla, this value caps at 255, but we've increased it to a maximum of 65535 accomodate later gen's higher experience yields. (The highest official value is Blissey's with 608, so going beyond this point may cause exponential gains that could break the system 😱)
    - If you noticed, Mew's had some `#if`s, `#elif`s and `#endif` around it. This is because its yield has changed over time, and we let you choose which ones you want. This is not relevant to our Mewthree however, so we can just put a single `.expYield = 255,` line here.
- `evYield_HP`, `evYield_Attack`, `evYield_Defense`, `evYield_Speed`, `evYield_SpAttack` and `evYield_SpDefense` are how many EVs does the Pokémon give when they're caught. Each of these fields can have a value of 3 at most. Officially, no Pokémon give out more than 3 EVs total, with them being determined by their evolution stage (eg, Pichu, Pikachu and Raichu give 1, 2 and 3 Speed EVs respectively), and they tend to be associated with its higher stats. Since our Mewthree is a Special Attack monster, we'll be consistent and make it give out 3 Special Attack EVs, but you're always free to assign whatever you feel like :)
    - Notice that the other `evYield` fields are not there. In C, numbers in a struct default to 0, so if we don't specify them, they'll be 0 all around! Less lines to worry about :D
- `itemCommon` and `itemRare` are used to determine what items is the Pokémon holding when encountering it in the wild.
    - 50% for `itemCommon` and 5% for `itemRare` (boosted to 60%/20% when the first mon in the party has Compound Grass or Super Luck)
    - If they're both set as the same item, the item has a 100% chance of appearing.
- `genderRatio` is a fun one.
    - There are 4 ways of handling this
        - `PERCENT_FEMALE` is what most Pokémon use, where you define how likely it's gonna be female. It supports decimals, so you can put `PERCENT_FEMALE(12.5)` to have a 1 in 8 chance of your mon to be female.
        - `MON_MALE` guarantees that all mon of this species will be male (eg. Tauros)
        - `MON_FEMALE` guarantees that all mon of this species will be female (eg. Miltank)
        - `MON_GENDERLESS` makes your species genderless, unable to breed with anything but Ditto to produce eggs. Most Legendaries are this, so we'll be chosing this as Mewthree's gender ratio.
    - When working with evolution lines and don't want their genders to change after evolving, be sure that their gender ratios match their stages and evolution methods. Azurill is the only case where there's a mismatch, causing 1/3 of all Azurill to change from Female to Male. <!--Trans rights :)-->
    - You might be wondering why some species have multiple defines for their genders, like `SPECIES_MEOWSTIC_(FE)MALE`. This is because those species have different stats and data from each other, so they're defined internally as different forms with `MON_MALE` and `MON_FEMALE` as gender ratios. If your species evolves depending on its gender and the evolutions have different stats, be sure to apply the correct evolution method!
- `eggCycles` determines how fast an egg of this species will hatch. Doesn't matter much for evolved species or those that can't lay eggs, but we add the field here just in case.
- `friendship` determines the amount of friendship of the mon when you catch it. Most Pokémon use `STANDARD_FRIENDSHIP`, but this creature of chaos does not want to be your friend, starting with 0.
- `growthRate` determines the amounts of experience required to reach each level. Go [here](https://bulbapedia.bulbagarden.net/wiki/Experience) for more info.
- `eggGroups` are used for breed compatibility. Most Legendaries and Mythicals have the `EGG_GROUP_NO_EGGS_DISCOVERED` group, and so does our Mewthree. Go [here](https://bulbapedia.bulbagarden.net/wiki/Egg_Group) for more info.
- `abilities` determines the potential abilites of our species. Notice how I also set the ability to `ABILITY_INSOMNIA`, so our little monster doesn't even need to sleep anymore. You can find the abilities for example here [include/constants/abilities.h](../blob/master/include/constants/abilities.h).
    - When both slot 1 and 2 are defined as not being `ABILITY_NONE`, their starting ability will be decided on a coin flip using their personality. They can later be changed using an Ability Capsule.
        - Certain Pokémon such as Zygarde and Rockruff have different forms to add additional abilities. As such, they cannot be changed using an Ability Capsule (though the Zygarde Cube can change Zygarde's ability by changing them to their corresponding form)
    - The 3rd slot is for Hidden Abilities. If defined as `ABILITY_NONE`, it will default to Slot 1 (eg. Metapod doesn't have a Hidden Ability, but Caterpie and Butterfree do). Go [here](https://bulbapedia.bulbagarden.net/wiki/Ability#Hidden_Abilities) and [here](https://bulbapedia.bulbagarden.net/wiki/Ability_Patch) for more info.
        - If the array is defined as `{ABILITY_1, ABILITY_2}`, the Hidden Ability is set as `ABILITY_NONE`.
- `bodyColor` is used in the Pokédex as a search filter.
- `noFlip` is used in to prevent front sprites from being flipped horizontally and cause weird issues, like Clawitzer's big claw changing sides.

That's all the basic fields present in vanilla emerald, so now let's take a look at the new fields added by the expansion.

## 4.- Species Flags

```diff
 const struct SpeciesInfo gSpeciesInfo[] =
 {
     ...
     [SPECIES_MEWTHREE] =
     { 
        ...
        .abilities = { ABILITY_INSOMNIA, ABILITY_NONE, ABILITY_NONE },
        .bodyColor = BODY_COLOR_PURPLE,
+       .isLegendary = TRUE,
+       .allPerfectIVs = TRUE,
    },
 };
```
Each species flag provides properties to the species:
- `isLegendary`:
    - Guarantees 3 perfect IVs upon generating the Pokémon[*](########## "As long as `P_LEGENDARY_PERFECT_IVS` is set to `GEN_6` or higher").
- `isMythical`:
    - Guarantees 3 perfect IVs upon generating the Pokémon[*](########## "As long as `P_LEGENDARY_PERFECT_IVS` is set to `GEN_6` or higher").
    - Is skipped during Pokédex evaluations.
        - Unless it also has the `dexForceRequired` flag.
    - Cannot obtain Gigantamax factor via `ToggleGigantamaxFactor`.
- `isUltraBeast`:
    - Guarantees 3 perfect IVs upon generating the Pokémon[*](########## "As long as `P_LEGENDARY_PERFECT_IVS` is set to `GEN_6` or higher").
    - Beast Ball's multiplier is set to x5 for this species.
        - All other ball multipliers are set to x0.1.
- `isParadoxForm`:
    - Currently has no functionality but can be utilized by users for their own benefits.
- `isMegaEvolution`:
    - A Mega indicator is added to the battle box indicating that they're Mega Evolved.
    - The species doesn't receive affection benefits.
    - Required when adding new Mega Evolutions.
- `isPrimalReversion`:
    - A Primal Reversion indicator (Alpha or Omega for Kyogre/Groudon respectively) is added to the battle box indicating that they're Primal Reverted.
    - Required when adding new Primal Reversions.
- `isUltraBurst`:
    - Required when adding new Ultra Burst forms.
- `isGigantamax`:
    - Used to determine if Gigantamax forms should have their GMax moves or not.
    - Required when adding new Gigantamax forms.
- `isAlolanForm`, `isGalarianForm`, `isHisuianForm`, `isPaldeanForm`:
    - In the future, these will be used to determine breeding offspring from different based on their region.
- `cannotBeTraded`:
    - This species cannot be traded away (like Black/White Kyurem).
- `allPerfectIVs`:
    - Guarantees 6 perfect IVs upon generating the Pokémon (like LGPE's Partner Pikachu and Eevee).
- `tmIlliterate`:
    - This species will be unable to learn the universal moves.

*: As long as `P_LEGENDARY_PERFECT_IVS` is set to `GEN_6` or higher.

## 5.- Species Name

```diff
 const struct SpeciesInfo gSpeciesInfo[] =
 {
     ...
     [SPECIES_MEWTHREE] =
     { 
        ...
        .isLegendary = TRUE,
        .allPerfectIVs = TRUE,
+       .speciesName = _("Mewthree"),
    },
 };
```
The `_()` underscore function doesn't really exist - it's a convention borrowed from GNU gettext to let `preproc` know this is text to be converted to the custom encoding used by the Gen 3 Pokemon games.

## 6.- Define its cry

Time for audio!
We first need to convert an existing audio file to the format supported by the expansion.

Most formats are supported for conversion, but for simplicity's sake, we're gonna use this [mp3 file](https://cdn.discordapp.com/attachments/1206424179197349924/1206424212403920996/mewthree.mp3?ex=65dbf51a&is=65c9801a&hm=b174f8f11c90a1dae62485bd05c1e880ed9d4a33dcd2e92be3dfca63c55a3f07&).

Now, let's copy the file to the `sound/direct_sound_samples/cries` folder.
Once that's done, let's run the following command:
```
ffmpeg -i sound/direct_sound_samples/cries/mewthree.mp3 -c:a pcm_s8 -ac 1 -ar 13379 sound/direct_sound_samples/cries/mewthree.aif
```
This will convert your audio file to .aif, which is what's read by the compiler. Remember to remove the old mp3 file, as we're not gonna need it anymore! (Unless you want to tinker around with it via audio program, so you do you.)

Let's add the cry to the ROM via [sound/direct_sound_data.inc](../blob/master/sound/direct_sound_data.inc).

```diff
.if P_FAMILY_PECHARUNT == TRUE
	.align 2
Cry_Pecharunt::
	.incbin "sound/direct_sound_samples/cries/pecharunt.bin"
.endif @ P_FAMILY_PECHARUNT

+   .align 2
+Cry_Mewthree::
+   .incbin "sound/direct_sound_samples/cries/mewthree.bin"

```

Then we add the cry ID to [include/constants/cries.h](../blob/master/include/constants/cries.h):

```diff
enum {
    CRY_NONE,
    ...
#if P_FAMILY_TERAPAGOS
    CRY_TERAPAGOS,
#endif //P_FAMILY_TERAPAGOS
#if P_FAMILY_PECHARUNT
    CRY_PECHARUNT,
#endif //P_FAMILY_PECHARUNT
+   CRY_MEWTHREE,
    CRY_COUNT,
};
```

And then link it in [sound/cry_tables.inc](../blob/master/sound/cry_tables.inc). `cry_reverse` in particular is for reversed cries used by moves such as Growl. The order of these two tables should match the order of the cry IDs, otherwise they'll be shifted.

```diff
	cry Cry_Terapagos
	cry Cry_Pecharunt
+	cry Cry_Mewthree
```
```diff
	cry_reverse Cry_Terapagos
	cry_reverse Cry_Pecharunt
+	cry_reverse Cry_Mewthree
```

Lastly, we add the cry to our species entry
```diff
 const struct SpeciesInfo gSpeciesInfo[] =
 {
     ...
     [SPECIES_MEWTHREE] =
     { 
        ...
        .isLegendary = TRUE,
        .allPerfectIVs = TRUE,
        .speciesName = _("Mewthree"),
+       .cryId = CRY_MEWTHREE,
    },
 };
```

And let's see how it sounds in-game:
https://github.com/rh-hideout/pokeemerald-expansion/assets/2904965/bf1d23f0-e252-41dc-b801-d6763a734092

Good! Our monster now has a mighty roar!

# To be continued...