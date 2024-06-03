# Description and Features 
- Basic uno browsergame 

- Start page where you can choose a name and log in to the game
- Mark when you are ready and when all players are ready, the game will start automatically
- Play the game with your friends according 

* Here a Picture of the login page *


# Architecture and design 
- Split game architecture where the game logic is handled on both sides

- Each enemy player has his or her own box at the top, where it is displayed how many cards the player possesses. 
- One covered and one uncovered card are placed in the middle 
- The covered card must be clicked if a card needs to be drawn 
- The uncovered card dictates what card can be played next
- The color of the players frame at the top indicate who's turn it is

* Here a gif that shows how the game is played *

# Lessons learned 

- How to provide html and javascript files via a server
- How to program javascript 
- How to implement a live connection between a server and multiple clients via a web socket

- How not to split the tasks between the server and client
- I have learned that the server has to handle the entire game logic, so that the client only receives the information that is displayed in the browser. Simultaneously the client only sends back the bare minimum input of the user so that the entire game logic can be handled by the server







