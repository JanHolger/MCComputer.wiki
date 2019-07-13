# BIOS API
This api allows you to access the computers functions. It's available in global scope.

## BIOS.pull
### Params
None
### Returns
Event - one event from the event queue

## BIOS.dispatch
### Params
string - event
object - params
### Returns
void - dispatches an event

## BIOS.sleep
### Params
number - milliseconds
### Returns
void - sleeps for the given time

## BIOS.clock
### Params
None
### Returns
number - time since boot in milliseconds

## BIOS.time
### Params
None
### Returns
number - unix timestamp in seconds

## BIOS.date
### Params
number - unix timestamp
### Returns
DateAPI - the date api for the given time

## BIOS.getPlayer
### Params
string - uuid
### Returns
PlayerAPI - the player api for the given uuid

## BIOS.getComponents
### Params
None
### Returns
ComponentAPI[] - All components built into the computer

## BIOS.getComponentsByType
### Params
string - type
### Returns
ComponentAPI[] - all components with the given type

## BIOS.getComponent
### Params
string - address
### Returns
ComponentAPI - the component behind the given address

## BIOS.debug
### Params
string - log
### Returns
void - Outputs the given string to the server console