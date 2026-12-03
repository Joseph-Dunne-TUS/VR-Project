README For Project Documentation and Report - A00327279 Joseph Dunne.

All labs completed from Learn with VR Unity Course.
Using what I have learned from the VR Tutorials I created a Tabletop experience and I based my project off of the board game LUDO.
# Report of Features:
## Locomotion:
- Can move freely moving the left thumbstick allowing the user walk around freely in the level.
- Can also teleport pushing the right thumbstick forward on any teleport anchor.
- Turn camera using the right thumbstick left and right, can 180 pushing backwards.

## Grabbable Objects:
- Grabbable board Pieces and dice.
- Dice has Physics Material to simulate bounciness rolling the dice.
<img width="886" height="118" alt="image" src="https://github.com/user-attachments/assets/ff7e5fe0-3bd6-4150-ad77-f6dab339d159" />

## Sockets:
- The board is covered in sockets to attach the different colour pieces too.
- For the Center pieces coloured sockets can only attached to the same coloured layer so you cannot piece other colour pieces on another colour.
- Every Socket in the project has layer detection attached so the user cannot attach other game objects to the sockets.
<img width="230" height="500" alt="image" src="https://github.com/user-attachments/assets/7f22d54f-e100-4788-988b-311c84bca20e" />

## Audio and Haptics :
- When rolling the dice it makes sounds when shaken and also on activation
- Board pieces also have sound attached to them aswell.
<img width="477" height="164" alt="image" src="https://github.com/user-attachments/assets/5ee600b4-d319-4107-af35-489682e5f315" />

## Activation Events:
- When triggering the dice generates a random number between 1-6 and displays the message to player UI.
- Can activate the dice to play a rolling sound to simulate shaking the dice.
- Buttons pressed hide and show UI elements based on what was presssed such as resetting the scene.
<img width="461" height="249" alt="image" src="https://github.com/user-attachments/assets/2a7869c9-ed4c-41e6-9958-80f11245a128" />

## Direct and ray interactors:
- Teleport rays allow the player to teleport on a surface and user can also change between them.
- Near-far interactors so the player can grab the pieces and dice.
- Poke interactors work for the UI Buttons aswell.

  
## User Interface:
- Start Scene with a simple introduction and basic explanation of the rules, hidden once all messages have been read.
- Pressing the reset scene button prompts the user with a button if they would like to reload the scene.
- When the player triggers the dice it displays an UI Message that displays what number they got from their roll.
<img width="717" height="430" alt="image" src="https://github.com/user-attachments/assets/b968b8a8-60bb-47a9-9ac9-dabcd6d4752d" />


# Reflection
After finishing the project I was happy enough with the features and making sure it showed my understanding of the features learned from the tutorials and having everything working and fixing any bugs with the project, but due to time constraints there was some bonus features I would have liked to add to the project if I had more time, such as AI opponents so the player would be prompted to choose a colour and then be able to play against other opponents with win conditions. Another feature I would've I liked to do was spruce up some of the UI elements and features of hiding the UI and displaying game features like displaying a message not being able to play a piece on an area.
<img width="1015" height="519" alt="image" src="https://github.com/user-attachments/assets/171a20e2-e4a1-48b4-826e-73d3ab58de2b" />
