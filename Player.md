# Player
This object represents a player.

## Properties
_uuid_ - the uuid of the player  
_name_ - the players username

## Methods
### sendMessage(message)
Sends the given message to the player
### sendChat(type, json)
Sends a raw chat packet to the player (type 1 for chat, type 2 for action bar)