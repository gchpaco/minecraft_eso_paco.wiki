# What do we have that...

### Table of Contents

1. [Ore multiplication](#oremultiplication)
1. [Spawn prevention](#spawnprevention)
1. [Crop acceleration](#cropacceleration)
1. [Farm automation](#farmautomation)
1. [Lumber automation](#lumberautomation)
1. [Liquid Fuels](#liquidfuel)

<a name="oremultiplication"/>

### Multiplies Ore

1. Tinkers' Construct
    * Requires grout and lava to start, but no wasted early metal
        * Grout is sand, clay, and gravel. Can be annoying to find all three early on
    * Can process metals and some other materials, but not gems or redstone
1. Magneticraft
    * Requires a minimum of iron to start (for the sluice), but nothing else difficult to find
    * Can only process metals at present
1. Horse Power
    * No metal requirement to start, does require work-animal (horse, donkey, mule, tortoise)
        * Hand powered version also available, but doesn't reach 2x.
1. Extra Utilities 2
    * Requires a small amount of redstone and iron to start, but is gentle about it
        * eso doesn't trust exu2 anymore for ill-remembered reasons
1. Actually Additions, Thermal Expansion, Immersive Engineering
    * Requires a diverse ore set to get started
         * each can multiply just about anything that can be multiplied

<a name="spawnprevention"/>

### Prevents Spawns

1. Astral Sorcery
    * Lucerna crystals require attunement array, about halfway through the tech tree
    * Alternatively there is the cave illuminator which is available much earlier on, but is slow.
1. Torch Master
    * Mega torch is expensive, doesn't prevent spawners, but passive.  Like the exu1 magnum torch.
1. Mob Totems
    * One of the totem heads prevents spawning, for the cost of gunpowder now and again.  Automatable.

<a name="cropacceleration"/>

### Crop acceleration (automatic)

1. Astral Sorcery
    * Aevitas crystals require attunement array.
    * Aevitas attunement has a perk that will constantly grow things around the player passively.
1. Botania
    * Agricarnations require mana, but are relatively easy to make.
1. Actually Additions
    * Worms work well only on regular vanilla dirt, although they can be made to work on BoP soils; they hydrate and till the soil automatically and give occasional growth bonuses.
    * Greenhouse glass buffs crops growith underneath it.
1. Thermal Cultivation
    * Phytosoil gives a daytime only growth buff, and is upgradable.  At the maximum tier, it performs noticably better than ActAdd worms, but only during the day.
1. Rustic
    * Rustic's fertile soil is automatically hydrated, will accept sugar canes, but does not otherwise give substantial growth buffs.
1. Reliquary
    * Lilypad of Fertility is a bit tricky to get sometimes, as it is dependent on slime pearls, but it can be quite effective.

<a name="farmautomation"/>

### Farm automation

Here 'farm' is understood to mean 'conventional crops'.  Specialized crops like IE hemp, pumpkins, melons, cacti, sugar cane all have specialized solutions as well.

1. Powered Thingies
    * The 'Crop Farm' and 'Farmer Machine' cover a fair cross-section of growables.
    * Crop Farm handles all standard crops (plant crop on vanilla farmland, wait, break crop), with very few exceptions (rustic herbs, for instance).
    * Farmer Machine with Bushmaster upgrade can handle many bush-type objects, including rustic crop stake plants.
1. Botania
    * There are a number of Botania builds readily available for making dispensers + drum of the wild into a crop farm.  They're inconvenient in a number of ways, and have an unavoidable tendency to break crops not yet fully grown, but they will work.  [Riskable has the standard one, video only.](https://www.youtube.com/watch?v=XiS1bDtiLqM)
1. Actually Additions
    * The farmer block works reasonably well; it wants a lot of power, it farms a large area (around 9x9) and it wants to be a monoculture.  It was designed first for ActAdd canola, and works well there but is clumsy for smaller farms.
1. Forestry Multifarms
    * Inconvenient, but will work.  The manual crop farm is supposed to be able to handle arbitrary manually specified layouts.  Expensive in materials—quite a bit of tin, in particular.
1. Thermal Expansion Phytogenic Insolator and Immersive Engineering cloche
    * Not a farm in the usual sense; these are both machines that encapsulate a single crop farm.  The TE version requires phytogro as a fertilizer, which can be a nuisance to make; the cloche is arguably too productive and very flexible.
1. RFTools builder
    * It's fairly straightforward to get a builder to harvest blocks with only the right metadata, and then for another builder to replant.  Clumsy.
    * Caveat: Requires diamonds (and pretty solid power generation) to get going.
1. Some sort of horrible mechanical user + integrated dynamics tunnel farm.
    * Same problems with the Botania solution but less scalable.

<a name="lumberautomation"/>

### Lumber automation

Lumber here being a tree farm.  Many simple tree farms have serious issues because of some mod, probably reccomplex, that periodically causes vanilla saplings to grow in strange, attractive, extremely irritating to harvest forms.

1. Powered Thingies
    * Tree Farm behaves much like the Manufacturing Reloaded equivalent in previous minecraft versions, and is impressively robust, handling most trees in our pack. Its weakness is any tree with diagonal connections (such as vanilla acacia), but few mechanisms reliably get all such trees.
1. Botania
    * The standard Botania birch farm can be adapted for olive trees.  Not the best farm in the world, but it will work reasonably well.
1. Forestry Multifarms
    * Inconvenient, but will work.  Vanilla saplings tend to get converted into Forestry specific saplings, which is occasionally a nuisance, but they'll work with modded saplings and leave them unmolested.  Expensive in materials—quite a bit of tin, in particular.
1. Thermal Expansion Phytogenic Insolator
    * There is an augment for the phytogenic insolator that makes it possible to farm trees.  It's not very productive with the basic phytogro fertilizer, and getting more advanced fertilizers is kind of a nuisance, but it will work, with the occasional sapling injection (as the insolator does not yield one sapling of output for one sapling of input 100% of the time).  Regrettably the cloche does not have an analog.
1. RFTools builder
    * The same properties apply as for crop farms, but the builder is notable because it's one of only a handful tools we have at present that can really handle a large farm with numerous planting locations.  Set the builder to mine logs, set another builder to plant saplings, and it works.  Only supports monocultures.
    * Similarly, the same caveats regarding requirements (diamonds, power) are still pertinent. 
1. Mechanical user + lumber axe + some redstone to determine if tree growth has happened.
    * Expensive, and the lumber axe is not 100% with reccomplex trees.  This will work well with Rustic trees, however.

<a name="liquidfuel"/>

### Liquid Fuel Refinement Chains

1. Thermal Expansion
    * Resin -> Tree Oil
    * Crude Oil/Liquefacted Coal -> Naphtha -> Refined Fuel
1. Immersive Engineering
    * Creosote
    * Plant Oil -> Ethanol -> Biodiesel
1. Forestry
    * Plant objects/Fruit Juice -> Biomass -> Ethanol
1. Immersive Petroleum
    * Crude Oil -> Lubricant/Diesel/Gasoline
1. Advanced Generators
    * Solid Fuel -> Syngas
1. Custom to pack
    * AdvGen Syngas -> IP Diesel (as a compatibility compromise, to let 'syngas' work in TE dynamos)
