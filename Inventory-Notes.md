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

## Slot Handling

When the mouse is clicked the method `InventoryScreen#onMouseClick` is called, which calls its super (`HandledScreen#onMouseClick`), which calls `ClientPlayerInteractingManager#clickSlot` which executes the following code:

`short s = player.currentScreenHandler.getNextActionId(player.inventory);
ItemStack itemStack = player.currentScreenHandler.onSlotClick(slotId, clickData, actionType, player);
this.networkHandler.sendPacket(new ClickSlotC2SPacket(syncId, slotId, clickData, actionType, itemStack, s));
return itemStack;`

**Breakdown:**

The function `ScreenHandler#getNextActionId` runs on the client and increments the member of type short `actionId` before returning it. This is used for sending a packet later. The next line sets the variable `itemStack` to the result of `ScreenHandler#onSlotClick`, which returns the result of a try except, which is trying to execute the descriptively named `ScreenHandler#method30010`. This method executes several complex behaviors depending on the action type, but is generally used to change the contents of slots. Next the client and server are synchronized and the itemStack is returned.

## Armor Rendering

The rendering of armor is handled in `ArmorFeatureRenderer#render`, this call `ArmorFeatureRenderer#renderArmor` four times, one for each armor slot. These in turn call `LivingEntity#getEquippedSlot` and pass in the specific slot they're looking for. By default this class is uninitialized. `PlayerEntity` initializes the method with:

`if (slot == EquipmentSlot.MAINHAND) {
            return this.inventory.getMainHandStack();
        } else if (slot == EquipmentSlot.OFFHAND) {
            return (ItemStack)this.inventory.offHand.get(0);
        } else {
            return slot.getType() == Type.ARMOR ? (ItemStack)this.inventory.armor.get(slot.getEntitySlotId()) : ItemStack.EMPTY;
        }`

The variable `slot` is of type `EquipmentSlot`, and stack of type `ItemStack`.

