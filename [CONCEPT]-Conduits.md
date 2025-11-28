## Conduits
Conduits are multiparts which are capable of handling multiple types of traffic, like power, items, data and networking all in one. Additionally, multiple channels can be run in conduits, each requiring appropriate amount of materials. Each conduit type creates a coherent network, which automatically connects with other adjacent conduits of the same type. Conduits need to be explicitly connected to machines to work.

### Item Conduit
Transfers items. Currently the cheapest conduit. Create 16 using 1 straight item pipe in Conduit Factory.
### Power Conduit
Transfers Power. Create 4 using an appropriate power cable in Conduit Factory.
### Network Conduit
Connects to Storage Networks. Create 4 using a Network Cable.
### Advanced Network Conduit
Connects to Storage Networks and governs how machines can use the networks. Create 4 using an Advanced Network Cable.
### Signal Conduit
Connect logic signals using OR logic for inputs. Create 4 using a WireWorld wire.
### Compund Conduit
Transfers entire conduit networks. Does not connect to non-conduit machines like furnaces and assemblers. Incapable of carrying Compund Conduits.
* Machine: Conduit Factory LV
* 64 Basic Circuit
* 256 Item Conduit
* Output: 4 Compund Conduit

## Conduit Machines
These machines manipulate conduit networks instead of just items they carry.
### Conduit Router
Manages conduit connections between conduit networks carried by Compound Conduits.

## Conduit Factory
Creates various conduits. Conduits are typically cheaper than full block wires/pipes

## Crafting
To create conduits, you'll need to craft Wiring Trays and Conduit Wires using a Conduit Factory.
### Wiring Tray (initial)
* Machine: Crafting
* | Rudimentary Sheet | Rudimentary Sheet | Rudimentary Sheet |
  |-------------------|-------------------|-------------------|
* Output: 1 Wiring Tray
### Wiring Tray (optimized)
* Machine: Conduit Factory ULV or higher
* Energy: 100 kJ
* 1 Rudimentary Sheet
* 1 Paper
* Output: 16 Wiring Tray

### Conduit Factory ULV
* Machine: Assembler ULV
* 64 Wiring Tray
* 64 Item Pipe - straight
* 4 Primitive Circuit
* Output: 1 Conduit Factory ULV
### Conduit Factory VLV
* Machine: Assembler ULV
* 1 Conduit Factory ULV
* 256 Wiring Tray
* 128 Iron Sheet
* 32 Item Conduit
* 16 Medium Copper Power Conduit
* 4 Basic Circuit
* Output: 1 Conduit Factory VLV
### Conduit Factory LV
* Machine: Assembler VLV
* 1 Conduit Factory VLV
* 128 Wiring Tray
* 128 Steel Sheet
* 32 Network Conduit
* 16 Medium Silver Power Conduit
* 4 Enhanced Circuit
* Output: 1 Conduit Factory LV
### Conduit Factory MV
* Machine: Assembler LV
* 1 Conduit Factory LV
* 256 Wiring Tray
* 128 Stainless Steel Sheet
* 32 Compound Conduit
* 16 Medium Gold Power Conduit
* 4 Refined Circuit
* Output: 1 Conduit Factory MV
