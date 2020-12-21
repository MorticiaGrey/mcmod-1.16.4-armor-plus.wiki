This is a doc for taking notes on the player inventory system

**Version 1.16.4**

## Adding slots

The method `PlayerScreenHandler#addSlot` is used to add slots, this is done in the method `PlayerScreenHandler#<init>`. Exactly by what method the slots interact with the inventory is partially unknown.

## Increasing inventory size

The variables `offHand`, `main`, and `armor` in `PlayerInventory` are lists which contain the item data in the inventory. Currently, I am using a mixin to extend the sizes of `offHand` (to add more offhand slots) and `main`, which is for the new gear slots. I could add another list for this but it would involve an increased workload.

## Order in which slots are made

Slots are created in an order which is though to be important when interpreting them. The order is as follows:

**[Slot Type] [Amount] [Line] [Index(es)] [Inventory Area]**

* Crafting Result Slot [x1] [46] [0] [Crafting Result]
* Crafting Input Slot [x4] [50] [0-3] [Crafting Input]
* Equipment Slot [x4] [56] [36-39] [Player Inventory]
* Inventory Slot [x27] [79] [9-35] [Player Inventory]
* Hotbar Slot [x9] [85] [0-8] [Player Inventory]
* Offhand Slot [x1] [89] [40] [Player Inventory]

[More Detailed Indexes](https://github.com/MorticiaGrey/mcmod-1.16.4-armor-plus/wiki/Exact-Indexes)

### Slots I'm removing

* Armor Slots
* Offhand slot

### Slots I'm adding

**In Mixin**

* Offhand Slot [x4] [39] [40-43] [Player Inventory]
* Gear Slot [x1] [41] [44] [Player Inventory]

This behavior occurs in `PlayerScreenHandler#<init>`