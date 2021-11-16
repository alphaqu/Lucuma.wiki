
# Selectors
- "*" select all lamps.
- "x" select a single lamp, example "1" to select lamp 1
- "x..y"select a range on lamps, example "1..6" selects lamp 1 2 3 4 5 6


# Values
- "#xxxxxx" sets a hex code on every channel. "#ff0000" will make channel 1 on, and 2, 3 off, (its red)
- "x" sets all channels to a ubyte value (0-255). example "255" will make every channel on the fixtures on max
- "c:x" sets a single channel to a ubyte value (0-255). example "6:255" will make channel 6 on the fixtures be on 255


# Instructions

## Wait. 
```
w2000
```
This will make it wait (x) amount of ms before continuing executing instructions
in the example above it will stop reading instructions for 2s

## Assignment. 
```
4 = #ff0000
```
this will assign the selector's lamps into the value instantly. 
In this example the lamps will be red

## Transition
```
1..6 = #ffffff in 100
```
this will make the selected lamps current values fade to the target value in x milliseconds
in the example above if the lamps were black in the state before the instruction it will take 100ms to make it go to white.

## Fading
```
1..8 = #ff0000 > #00ff00 > #0000ff > #ff0000 in 1000
```
the selector is the lamps you want to be fading and then you can fade between multiple values in 1 instruction.
"in x" is the total time for the fade. 

select all lamps from 1 to 8, and then fade from red to green to blue and then back to red in 1 second