# Manual
### BOM Workbench ![BOM Workbench](https://github.com/MultiMachineBuilder/MultiMachineBuilder/blob/master/textures/machine/BOMer.png?raw=true)
Creates Bills of Materials. To create a Bill of Materials, move items to be part of it into the right inventory, then select the BOM to overwrite on the left, then press "Make a Bill of Materials" to make one.

### Crafting tables ![](https://github.com/MultiMachineBuilder/MultiMachineBuilder/blob/master/textures/machine/assembly%201.png?raw=true) ![](https://github.com/MultiMachineBuilder/MultiMachineBuilder/blob/master/textures/machine/assembly%202.png) ![](https://github.com/MultiMachineBuilder/MultiMachineBuilder/blob/master/textures/machine/assembly%203.png?raw=true) ![](https://github.com/MultiMachineBuilder/MultiMachineBuilder/blob/master/textures/machine/assembly%204.png?raw=true) ![](https://github.com/MultiMachineBuilder/MultiMachineBuilder/blob/master/textures/machine/assembly%205.png?raw=true) ![](https://github.com/MultiMachineBuilder/MultiMachineBuilder/blob/master/textures/machine/assembly%206.png?raw=true)
Runs crafting recipes manually. Their sizes are clearly visible on the texture.
To encode a stencil, press the "←" button. To copy the recipe out of a stencil, press "→" instead. To activate the item, press the "!!!" button. To clear the grid, press the "×" button. To craft items once, press the "<<<" button.

# Automatic
### Timed Ingredient Packet Dispatcher ![The TIPD](https://github.com/MultiMachineBuilder/MultiMachineBuilder/blob/master/textures/machine/rationer.png?raw=true)
Takes items from any side. Bulk-transfers items according to the Bill of Materials to the blue output. Outputs any excess to the red output.
* Max packets per cycle: Maximum number of packets that are sent per one cycle.
* Ingredient margin: Defines how many times the specification items are allowed in the storage.
* Interval: Defines time in ticks between packets. 50 ticks is one second.
* Timed Ingredient Packet Dispatcher: Contains items that are to be dispatched.
* Bill of Materials: Contains the BOM which is the specification for the Timed Ingredient Packet Dispatcher.
* Inventory: The player's inventory. Items from there can be moved to the Timed Ingredient Packet Dispatcher or Bills of Materials moved to the Bill of Materials inventory.
* Exit: Leaves the UI

## Autocrafters ![Autocrafter 1](https://github.com/MultiMachineBuilder/MultiMachineBuilder/blob/master/textures/machine/autocraft1.png?raw=true) ![Autocrafter 2](https://github.com/MultiMachineBuilder/MultiMachineBuilder/blob/master/textures/machine/autocraft2.png?raw=true) ![Autocrafter 3](https://github.com/MultiMachineBuilder/MultiMachineBuilder/blob/master/textures/machine/autocraft3.png?raw=true) ![Autocrafter 4](https://github.com/MultiMachineBuilder/MultiMachineBuilder/blob/master/textures/machine/autocraft4.png?raw=true)
Available variants:
* Autocrafter 1 ![](https://github.com/MultiMachineBuilder/MultiMachineBuilder/blob/master/textures/machine/autocraft1.png?raw=true) - once per 64 ticks (1.28s)
* Autocrafter 2 ![](https://github.com/MultiMachineBuilder/MultiMachineBuilder/blob/master/textures/machine/autocraft2.png?raw=true) - once per 16 ticks (0.32 s)
* Autocrafter 3 ![](https://github.com/MultiMachineBuilder/MultiMachineBuilder/blob/master/textures/machine/autocraft3.png?raw=true) - once per 4 ticks (2/25 or 0.08 s)
* Autocrafter 4 ![](https://github.com/MultiMachineBuilder/MultiMachineBuilder/blob/master/textures/machine/autocraft4.png?raw=true) - once per 1 tick (1/50 or 0.02 s)

### Trash Can ![trash](https://github.com/MultiMachineBuilder/MultiMachineBuilder/blob/master/textures/machine/trash.png?raw=true)
Destroys any incoming items. Useful with Timed Ingredient Packet Dispatchers and autocrafting systems.

### Item Mover ![item mover](https://github.com/MultiMachineBuilder/MultiMachineBuilder/blob/master/textures/machine/imover.png?raw=true)
Extracts items from the red arrow side and sends them to the opposite side

### Dropped Item Collector ![image](https://github.com/user-attachments/assets/74e5326e-d970-482b-9cd7-390197b4999e)
Picks items up. Range configurable with "Configure dropped item extractors" tool.
* Player: The player's inventory. Items can be moved there.
* Collection period in ticks: Time between collections in ticks
* Inventory: The item collector's contents


# Data items