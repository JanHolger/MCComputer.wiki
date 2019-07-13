# Event
This object represents one event in the bios event system.

## Properties
_event_ - The event type

## Event Types
### bios.shutdown

### bios.gpu.click
_player_ - uuid of the player who clicked  
_screen_ - id of the screen  
_button_ - 0 for left, 1 for right-click  
_x_ - the x pixel  
_y_ - the y pixel  

### bios.gpu.input
_player_ - uuid of the player who entered the input  
_screen_ - id of the screen  
_x_ - the x pixel  
_y_ - the y pixel  
_message_ - the input