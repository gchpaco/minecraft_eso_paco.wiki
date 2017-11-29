First steps with various mods with esoteric starting conditions.

### Table of Contents
1. [Botania](#botania)
1. [Roots](#roots)
1. [Astral Sorcery](#astralsorcery)
1. [Compact Machines](#compactmachines)


<a name="botania"/>

# Botania

1. Initial gathering:
    1. 4 white petals, 2 brown petals, 1 red petal, 1 light grey petal (for a pure daisy and endoflame), any 4 other (for a wand of the forest, petal apothecary and 1 mana spreader)
        1. Each mystical flower gives 2 petals if directly crafted into petals, but 4 if bone meal is used to make a Tall Mystical Flower. Shears are necessary to harvest these.
        1. If the right color flowers can't be found naturally, Floral Fertilizer is either 1 bone meal and 4 floral powder, or 1 bone meal and 2 vanilla red dye and 2 vanilla yellow dye. This produces 3-4 mystical flowers.
    1. At least 12 logs and 5 smooth stone. *Much* more will be needed before long.
    1. One gold ingot
1. Once you have a pure daisy, begin making living wood and living rock until you can produce:
    1. Mana pool (5 living rock)
    1. Mana spreader (6 living wood, gold ingot, mystical petal)


<a name="roots"/>

# Roots 2

1. Initial preparation
    1. Find a circle
        * Look for shadows on the ground near pillars of vanilla cobble/mossy cobble
    1. Obtain books
        1. Finding a hut saves on mats, but might not be feasible
        1. Failing that, books are standard JEI recipes
    1. Craft mortar and pestle (standard JEI recipes)
        1. This requires diorite
        1. Not necessary if you found a hut; guaranteed to have a set
1. Make herbs
    1. Place key mat (bold item in herb list) on large node in stone circle
    1. Place remainder on small nodes
    1. Crops with growth stages must be fully grown
        * Wildroot and terra moss are the most important to start with
        * This is enough to make shatter, and wildfire, which are both fueled by wildroot.
        * Others can be added later if necessary
1. Farm herbs until you have an adequate supply
1. Make infuser and staff (standard recipes in JEI)
1. Craft spells.
    1. Place full recipe in mortar (ex. azure bluet, bonemeal, flint, terra moss, wildroot for Shatter)
    1. Right click mortar with pestle to get appropriate powder
    1. Right click infuser with the staff
    1. Right click with powder
    1. Staff now contains the supplied spell
1. Prepare powder pouch(s) for fueling spells
    1. Make powder pouch (standard recipe in JEI)
    1. fill powder pouch with fuel herbs (pouch, pestle, and some number of appropriate herb in a crafting grid)
        * ex wildroot for Shatter
    1. Repeat for additional spell types as needed

### Herbs
* Wildroot: **potato**, 2x wheat, 2x poppies
* Terra Moss: **grass**, 2x spruce leaves, 2x spruce saplings
* Moonglow Leaf: **white tulip**, oak sapling, birch sapling, oak leaves, birch leaves
* Aubergine Seed: **beetroot**, lilac, 3x spruce leaves
* Pereskia Blossom: **oxeye daisy**, 3x dandelion, peony

### Notable roots spells

```
Name(fuel): ingredients
   Notes
```

* Shatter(wildroot):  azure bluet, bonemeal, flint, terra moss, wildroot
    * Range further than reach but not extreme
    * Can mine obsidian, ardite, cobalt, possibly anything that can be mined
    * Can successfully harvest hives(!)
* Wildfire(wildroot):  orange tulip, orange dye, gunpowder, charcoal, wildroot
    * Flamethrower-esque damage spell.
* Growth Infusion(terra moss): terra moss, pereskia blossom, spruce sapling, lilac, birch sapling
    * Single tick of growth per use
    * Works on ender lily (although still rate limited by calendar)
* Petal Shell(aubergine seed, moonglow leaf): moonglow leaf, pereskia bulb, peony, pink dye, melon seed
    * Adds ablative defenses that stack up to three shots; one per cast.  They seem to last indefinitely.
* Sanctuary(aubergine seed, moonglow leaf): moonglow leaf, wildroot, vines, red tulip, red dye
    * Blocks incoming projectiles

<a name="astralsorcery"/>

# Astral Sorcery

1. Preparation
    * Locate a crystal bearing shrine; the large ones with the involved roof structure will have one, as will the ones that are smothered in sand.
    * Secure 1 coal, 2 crafting tables, 1 ender pearl, 2 aquamarines, and 16 marble.
1. Resonating wand
    * Break into the container under the crystal bearing shine, and place one of the crafting tables directly underneath the crystal.  If a faint line connects the crystal to the crafting table, then things are set up right.
    * Craft the wand in that crafting table, using the pearl, aquamarines, and two marble.
1. Luminous crafting table
    * At the crystal bearing shrine, at the crafting table under it, make sooty marble using the coal and 8 marble, then make the luminous crafting table with the remaining marble, one sooty marble, and the crafting table.
1. In parallel:
    1. At night while holding the resonating wand, puffs of light will emerge from the ground in some locations.  Underneath those buffs, close to bedrock, is a single rock crystal ore block, which may drop multiple crystals.  You need at least two ore blocks to really proceed, but more is better if they are convenient to find.
    1. Place the luminous crafting table down and open its GUI.  The meter at the bottom will fill partially—during the day, it will fill hardly at all.  Experiment a bit with other locations, but you don't have the tool to find the good locations yet.
1. Either of these steps will improve the starlight.
    * Make a sky wave resonator.
        1. Make a sky wave resonator using the crystal you got from the previous step in the luminous crafting table.  If you can't make it because there isn't enough starlight, starlight will increase as the y level increases.
        1. Holding the sky wave resonator, look around at night for inky black/blue clouds near the ground.  They are somewhat uncommon, you may not have one near you.  These represent locations that will receive increased starlight.
    * Make spectral relays.  Spectral relays are relatively easy to make blocks that, in combination with a small multiblock structure and a plain lens, can be placed around the altar to increase the amount of starlight given.  Three was enough for me to bootstrap an altar to t3 and make a collector crystal, which is then enough to make anything in the mod.


<a name="compactmachines"/>

# Compact Machines

1. Start with a Personal Shrinking Device (2 ender pearls, iron ingot, glass pane, book).
    * This is both a crucial tool for interacting with the machines, it's also an ersatz book. Don't mistake this for informative.
1. Make a set of Miniaturization Projectors (2 diamonds, eye of ender, redstone torch, your PSD)
    * This doesn't consume the PSD, fortunately.
    * You get FOUR from this one crafting recipe, so you don't need to do it more than once unless you for some reason need multiple arrays.
1. Clear out a MASSIVE FUCK SPACE for the miniaturization array.
    * You can't get anything productive done in the mod without at minimum a 5x5x5 workspace, which means a 13x13x13 array.
    * Strongly consider a bigger area. The maximum available recipe size requires a 25x25x25 array (although a 29x29x29 is possible)
1. Assemble miniaturization array.
    * It has pretty strong opinions about placement of the projectors, but it also gives you graphical guides for placement when you right click a projector.
    * The projectors will complain if there's any blocks touching the outside edges of the workspace (aside from down). 
    * You'll need to go up a bit for the larger arrays. While you're allowed to have a floor directly underneath the workspace, the projectors want to be centered relative the workspace faces.
1. Make Compact Machine Walls.
    1. Place a 3x3 of blocks of iron on the floor of the workspace.
        * Positioning within the workspace doesn't actually matter as long as the blocks are aligned on the x/z plane, and there's no other blocks in the workspace
    1. Toss in a piece of redstone dust to start the crafting process.
        * You can't do more than one batch at once with a given array.
        * Automation is presumably possible, but tedious at best.
1. Make tunnels (recipe in JEI).
    * You'll probably need a few of these per machine.
    * The recipe makes two.
1. Actually make some compact machines.
    1. The recipes are all hollow cubes. The table below includes the sizes and material costs.
        * The two highest tiers replace the cube edges with alternate blocks; gold for Giant, diamond for Maximum.
    1. Compact Machines are edited by using the PSD on one from the outside.
    1. Once inside, you can shift-right click straight down with the PSD to set your entry point for future visits.
        * DO NOT BUILD OVER YOUR ENTRY POINT
        * The mod DOES NOT make any attempt to save you from this error
    1. Place tunnels where needed to provide exterior connections to interior blocks.
        * Tunnels appear to be universal connections. They transit fluid, items, and energy, and appear bidirectional.
        * You can have at most 6 tunnels in one compact machine as no two tunnels can share an external face.
    1. Build as desired.
    1. Exit the compact machine by right-clicking any wall with the PSD.


Recipe | Recipe Size | Blocks | Trigger Item | Materials breakdown
--- | --- | --- | --- | ---
Personal Shrinking Device | 1x2x1 | 2 CMW | Redstone Dust | ~6 iron ingots, 1 redstone dust
Compact Machine Wall | 3x1x3 | 3x3 Block of Iron | Redstone Dust| 81 iron ingots, 1 redstone dust
Tunnel | 3x2x3 | See JEI | Redstone dust | 1 CMW, 1 hopper, 9 redstone dust
Tiny (3x3x3) Compact Machine | 5x5x5 | 98 CMW | Ender Pearl | ~249 iron ingots, 1 ender pearl
Small (5x5x5) Compact Machine | 7x7x7 | 218 CMW | Ender Pearl |  ~552 iron ingots, 1 ender pearl
Normal (7x7x7) Compact Machine | 9x9x9 | 386 CMW | Ender Pearl | ~978 iron ingots, 1 ender pearl
Large (9x9x9) Compact Machine | 11x11x11 | 602 CMW | Ender Pearl | ~1524 iron ingots, 1 ender pearl
Giant (11x11x11) Compact Machine | 11x11x11 | Ender Pearl | 486 CMW, 116 Gold | ~1231 iron ingots, 1044 gold ingots, 1 ender pearl
Maximum (13x13x13) Compact Machine | 11x11x11 | Ender Pearl | 486 CMW, 116 Diamond | ~1231 iron ingots, 1044 diamonds, 1 ender pearl

Workspace Size | Projector Footprint
--- | ---
1x1x1 * | 5x5x5
3x3x3 | 9x9x9
5x5x5 | 13x13x13
7x7x7 | 17x17x17
9x9x9 | 21x21x21
11x11x11 | 25x25x25
13x13x13 * | 28x28x28

* There are no 1x1x1 or 13x13x13 Miniaturization Projector recipes at this time



 