# How, what and when to send packages
All in docker containers.
TODO!
## Setup phase
### Features
* Lobby with friends only (private)
### Servers
* Lobby server - The lobby contains multiple game containers that will detach when a game starts. By detaching from lobby server at start of game, the game is not affected if the lobby server crashes. If however the lobby crashes, all connected games (not yet started) crash too.
* Chat server - With a chat service, the players within the game container can communicate. Separating the chat from
game servers, the chat server can crash without affecting the other services.
### Messages
* Join
* etc.
## Play phase
### Servers
* Dynamic environment (Rats, spawning levers)
* Physics
* Game Stats (non critical)

Run all in one container, but keep
divided into these three categories. This way it will be simple to divide them into multiple servers.
### Messages
## End phase
### Messages