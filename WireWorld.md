# Wires
## Conductor ![[W]](https://github.com/MultiMachineBuilder/MultiMachineBuilder/blob/master/textures/logic/wire.png?raw=true)
Turns into a head when receives 1 or 2 signals

## Head
Emits a signal and then turns into a tail ![[H]](https://github.com/MultiMachineBuilder/MultiMachineBuilder/blob/master/textures/logic/head.png?raw=true)

## Tail ![[T]](https://github.com/MultiMachineBuilder/MultiMachineBuilder/blob/master/textures/logic/tail.png?raw=true)
Turns into a conductor

# Gates
## 2 inputs
These gates receive a signal from DL and DR corners and process them into a result

### AND ![&](https://github.com/MultiMachineBuilder/MultiMachineBuilder/blob/master/textures/logic/AND.png?raw=true)
Active only if both inputs are enabled

### OR ![|](https://github.com/MultiMachineBuilder/MultiMachineBuilder/blob/master/textures/logic/OR.png?raw=true)
Active if any input is active

### XOR ![\\](https://github.com/MultiMachineBuilder/MultiMachineBuilder/blob/master/textures/logic/XOR.png?raw=true)
Active if only one input is active

## 1 input
### YES ![y](https://github.com/MultiMachineBuilder/MultiMachineBuilder/blob/master/textures/logic/YES.png?raw=true)
Provides the same signal

### NOT ![¬](https://github.com/MultiMachineBuilder/MultiMachineBuilder/blob/master/textures/logic/NOT.png?raw=true)
Negates the input signal

### Random if ![¬](https://github.com/MultiMachineBuilder/MultiMachineBuilder/blob/master/textures/logic/randomctrl.png?raw=true)
Sends a random signal, if is is turned on

# Switches
### Button ![🔲](https://github.com/MultiMachineBuilder/MultiMachineBuilder/blob/master/textures/logic/button.png?raw=true)
Emits a signal when clicked

### On Switch ![☑](https://github.com/MultiMachineBuilder/MultiMachineBuilder/blob/master/textures/logic/on.png?raw=true)
Emits a signal. Can be toggled by a player or Block Clicking Claw

### Off Switch ![☐](https://github.com/MultiMachineBuilder/MultiMachineBuilder/blob/master/textures/logic/off.png?raw=true)
Does not emit a signal. Can be toggled by a player or Block Clicking Claw

# Emitters
### Random ![⚄](https://github.com/MultiMachineBuilder/MultiMachineBuilder/blob/master/textures/logic/random.png?raw=true)
Emits 8 independent random signals, one for each corner and side

### Uniform Random ![yellow ⚄](https://github.com/MultiMachineBuilder/MultiMachineBuilder/blob/master/textures/logic/urandom.png?raw=true)
Emits a random signal in all directions

### Always true ![☑](https://github.com/MultiMachineBuilder/MultiMachineBuilder/blob/master/textures/logic/true.png?raw=true)
Emits a true signal in all directions

### World Load Detector ![tridents in 4 directions](https://github.com/MultiMachineBuilder/MultiMachineBuilder/blob/master/textures/logic/loadsensor.png?raw=true)
Emits a signal when the world is loaded

# Output devices
### Speaker ![⚄](https://github.com/MultiMachineBuilder/MultiMachineBuilder/blob/master/textures/machine/speaker%202.png?raw=true)
Plays a sound based on configuration:
* ONCE - when requested by a player
* REPEAT - repeats indefinitely
* ONCE_WHEN_POWERED - plays a sound when powered up, without stopping prematurely
* REPEAT_WHEN_POWERED - repeats a sound when powered up, without stopping prematurely
* ONCE_WHILE_POWERED - plays a sound when powered up, stopping prematurely after losing power
* REPEAT_WHILE_POWERED - repeats a sound when powered up, stopping prematurely after losing power

### Chatter ![[&excl;]](https://github.com/MultiMachineBuilder/MultiMachineBuilder/blob/master/textures/printer.png?raw=true)
Writes out the typed-int text when activated. Left click to change text

### Lamp ![](https://github.com/MultiMachineBuilder/MultiMachineBuilder/blob/master/textures/logic/off%20lamp.png?raw=true)
Turns green if it receives signal from any side: ![[!]](https://github.com/MultiMachineBuilder/MultiMachineBuilder/blob/master/textures/logic/on%20lamp.png?raw=true)

# Actuators
### Creative Block Placer ![](https://github.com/MultiMachineBuilder/MultiMachineBuilder/blob/master/textures/machine/placer.png?raw=true)
Places the selected block without limits. Avaliable in Creative Mode only.

### Block Clicking Claw ![](https://github.com/MultiMachineBuilder/MultiMachineBuilder/blob/master/textures/machine/claw.png?raw=true)
Clicks on a block in front of it. Does not open GUIs.

### Block Rotator ![](https://github.com/MultiMachineBuilder/MultiMachineBuilder/blob/master/textures/machine/CW.png?raw=true)
Rotates block in front of it. The direction may be reversed by clicking on it manually or with a Block Clicking Claw