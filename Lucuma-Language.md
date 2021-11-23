
# Syntax
## Selectors
- `*` select all fixtures.
- `x` select a fixture with the same number id. `1` will select fixture 1.
- `x..y` select a range of fixtures, `1..6` will select fixture 1 2 3 4 5 6.

## Values
- `#xxxxxx...` Will use hexadecimal to change the selected fixture channels. `1 = #ff00ff` will put channel 1 (red) on 255, 2 (green) on 0 and 3 (blue) on 255 on fixture 1
- `x` sets all channels to a unsigned byte value (0-255). `* = 255` will make every channel on all of the fixtures 255.
- `c:x` filters a value and only applies it to a single channel. In this case `1 = 8:255` will filter the channel value 255 to apply only on channel 8 instead of on every channel.

## Instructions

### wait
```
w:2000
```
This will make it wait 2000ms before continuing to the next instructions.

### set 
```
4 = #ff0000
```
this will assign the selector's lamps into the value instantly. 
In this example, the lamps will be turned red

### transition
```
1..6 = #ffffff in 100
```
this will make the selected lamps current values fade to the target value in 100 milliseconds
in the example above if the lamps were black in the state before the instruction, it will take 100ms to make it go to white.

### fade
```
1..8 = #ffffff > #000000 in 1000
```
The Fade instruction instantly turned fixtures `1..8` to `#ffffff` and then in 1000ms turned them to ``#000000`. You can also stack multiple fades like this.
```
1..8 = #ffffff > #000000 > #ffffff in 1000
```