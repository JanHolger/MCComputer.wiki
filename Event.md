# Event
This object represents one event in the bios event system.

## Properties
event - The event type

## Event Types
### bios.shutdown

### bios.gpu.click
player - uuid of the player who clicked  
screen - id of the screen  
button - 0 for left, 1 for right-click  
x - the x pixel  
y - the y pixel  

### bios.gpu.input
player - uuid of the player who entered the input  
screen - id of the screen  
x - the x pixel  
y - the y pixel  
message - the input