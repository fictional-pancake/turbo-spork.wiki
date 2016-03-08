## Initial Handshake
### auth (C->S)
Some sort of authentication data.  We'll figure that out later.

Example: ???
### join (C->S)
Join a specific game

`join:{name}`

Example: `join:pissedoffpatriots`
### join (C<-S)
A player has joined your room (this includes you)

`join:{name}`

Example: `join:Grumm`
### leave (C<-S)
A player has left the room

`leave:{name}`

Example: `leave:Notch`
### matchme (C->S)
Enter matchmaking, wait for enemies

`matchme`

Example: `matchme`
### gamestart (C<-S)
A game has started, load battlefield from data (base64 json?)

`gamestart:{battlefield data}`

Example: `gamestart:eyJub2RlcyI6W3sib3duZXIiOi0xLCJzdGF0cyI6e319XSwicGxheWVycyI6WyJ2cHpvbSIsImZvcnRuaW5qYSIsInBvcG9zb3IiXX0=`?
## During game
### attack (C->S)
Request to send troops to attack a node

`attack:{source},{destination}`

Example: `attack:0,1`
### send (C<-S)
A player has sent units to a node

`send:{unit group data}`

Example: `send:{"source":0,"dest":1,"sent":1457447897674,"time":2000}`
### death (C<-S)
A unit has died, contains info about node and team

`death:{node},{player}`

Example: `death:1,0`
### update (C<-S)
A node property has changed

`update:{node},{key},{value}`

Example: `update:0,owner,0`
### win (C<-S)
A player has won the game

`win:{winner}`

Example: `win:0`

## Misc.
### error (C<-S)
An error occured while parsing your message.  This may be followed by a kick.

`error:{message}`

Example: `error:Now is not the time to use that!`