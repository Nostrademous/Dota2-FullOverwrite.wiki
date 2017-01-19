**This is approximately how it is going to work and part of a later update!!**

To create item purchasing logic for a hero it is necessary to first create a file named item_purchase_HeroName.

In the newly created file both items.lua and item_purchase_generic_test.lua need to be integrated.  
There are six tables that can be filled with different item purchase routes:
* ItemsToBuyAsHardCarry
* ItemsToBuyAsMid
* ItemsToBuyAsOfflane
* ItemsToBuyAsSupport
* ItemsToBuyAsJungler
* ItemsToBuyAsRoamer

Note that you do not have to provide a complete table for each role.  
The roles are generated at the beginning of a match, so keep that in mind.  
If Antimage only has a support path he might not buy any items!

The last step is to fill the tables with life, you need to specifiy:
* Which items should be bought with starting gold or early into the game; **StartingItems**
* Which items are utility items, such as raindrops or flasks; **UtilityItems**
* Which items are absolute core, e.g. a battlefury on Antimage; **CoreItems**
* What items can be bought in the later stages of the game; **ExtensionItems**

Starting items will be bought first, then core and then extension items.  
Utility items are being bought whenever available or **necessary**.

The purchase logic splits heroes into cores and supports,  
supports will buy wards, courier upgradeds, dust etc. when needed / available.  
Cores will not buy any of those items unless they are specified under utility items.

Extension items are divided into two seperate tables, **OffensiveItems** and **DefensiveItems**.  
The bot will decide throughout the game which items he wants to buy depending on  
the enemies and the state of the game. It is important to consider which items are  
defensive and which ones are offensive, since that can vary on different the hero.

```lua
local ItemsToBuyAsHardCarry = {
    ..
    ExtensionItems = {
      {
        "item_butterfly", -- Could be good but won't be bought if an enemy already has monkey king bar
        ..
      }
      {
        "item_black_king_bar", -- Could probably be in offensive items on e.g. Sven!
        ..
      }
    }
}
```

Items that are not needed anymore will be sold, like poor man's shields or unneeded tangoes.  
But don't worry: Items that are going to be used in more expensive items will not be sold!

It is possible to buy parts of an item and then the rest, e.g. buying RoH first on Antimage.  
The purchase function detects if an item was already purchased and won't buy it a second time.
```lua
local ItemsToBuyAsHardCarry = {
    ..
    CoreItems = {
        "item_ring_of_health",
        ..
        "item_bfury"
    }
    ..
}
```


The item names have to be the ones stated in items.lua.  
You can add single items (stout shiel) or the "crafted" items (poor man's shield),  
you do not have to add every single part of the item to your table.

```lua
local ItemsToBuyAsHardCarry = {
    StartingItems = {
        "item_stout_shield",
        ..
    },
    ..
    CoreItems = {
        "item_poor_mans_shield",
        ..
    }
    ..
}
```

The last thing to do is to create a new instance of the generic item purchase class  
with the purchase tables (yes, even the ones that are empty!).

The following code is an empty item purchase file which only  
needs to be filled with the purchase paths and the name of the hero:

```lua
local items = require( GetScriptDirectory().."/items" )
local item_purchase = require( GetScriptDirectory().."/item_purchase_generic_test" )

local ItemsToBuyAsHardCarry = {}
local ItemsToBuyAsMid = {}
local ItemsToBuyAsOfflane = {}
local ItemsToBuyAsSupport = {}
local ItemsToBuyAsJungler = {}
local ItemsToBuyAsRoamer = {}

ToBuy = item_purchase:new(ItemsToBuyAsHardCarry,
                          ItemsToBuyAsMid,
                          ItemsToBuyAsOfflane,
                          ItemsToBuyAsSupport,
                          ItemsToBuyAsJungler,
                          ItemsToBuyAsRoamer)

function ItemPurchaseThink()
	local npcBot = GetBot()

	ToBuy:Think(npcBot)
end
```