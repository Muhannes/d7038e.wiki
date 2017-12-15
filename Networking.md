# How, what and when to send packages
## Overview of network setup
[Link to picture of network setup](https://imgur.com/SyVrqII)

(Almost) All in docker containers.
## Setup phase
### Features
* Lobby with friends only (private)
### Servers
#### Lobby server 
* The lobby contains multiple game containers that will detach when a game starts. By detaching from lobby server at start of game, the game is not affected if the lobby server crashes. If however the lobby crashes, all connected games (not yet started) crash too.
* The master of all games, i.e. game servers connect to lobby.
### Messages
* Join(username) - client tells server what username it wants.
* JoinLobbyRoom - Client requests to join a lobby room.
* LeaveLobbyRoom - Clients tells server it is leaving a lobby room.
* LobbyRoom - Server sends information about current lobby room(s).
* Ready - Clients tells server it is ready to start.
## Play phase
### Services
#### Setup service
* places out players
* decides who is monster
#### NPC (Rats and levers)
#### Physics Service 
* Player (Pos, vel)
#### Sound Service
* what sound and where


#### Game Stats (data not required to be sent superfast)
* Number of traps
* Amount of HP
* Stamina
* Players alive
* Number of monsters
* Notify player died
* Notify winners / Losers


Run all in one container, but keep
divided into these three categories. This way it will be simple to divide them into multiple servers.
### Messages
## End phase
### Messages
## Chat service
With a chat service, the players within the game container can communicate. Separating the chat from game servers.
### Servers
* Chat server - The chat server can crash without affecting the other services.
### Messages
* ChatMessage - Simple message containing a text and maybe a game/lobby ID.