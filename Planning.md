# 2019 Programming Assessment
My game will be pretty generic as it needs to be easy to understand for a seven year old. You will have to shoot enemies in the air while jumping over rocks coming towards you on the ground.

### Inputs:
Player's name, number of lives, click to stop and start game, pressing up, down, left, right and space to jump, fall, move left, right, and shoot respectively.

### Outputs:
Display score, number of lives remaining, players name, enemies and rocks moving right to left, and person moving up, down, left, right and shooting.

### Variables:
Lives as integer, score as an integer, area as rectangle, person as bitmap

### Processing:
The program needs to move the enemies across the panel from right to left. The program needs to check for collisions between the person and the enemies/rocks, and whether they have passed the player and hit the left edge of the screen; then update the score and lives appropriately. If a certain score is reached, the players speed increases. Another timer will be used to animate the enemies, and another to animate the person. The program also needs to check for a keydown event to see whether the up, down, left, right or space key was pressed, to move the person and shoot. There will also be a key up event to allow for smooth movement.

### Pseudocode:
Display the initial screen.

Declare the variables to be used.

Display instructions

get a valid player name

get a valid number of lives

once both are entered, grey them out disabling later changes and unlock start button.

When the user clicks ‘Start’, enable timers to start the game.

Repeat

Move enemies across the screen.

Move rocks across the screen.

Move the player’s character left, right, up or down in response to the arrow keys.

Shoot in response to key press.

If an enemy is shot then

Remove enemy
Place enemy back on the right of the screen
Increase score by 1.
Display the score.
If something hits the player then

Decrease lives by 1
Display the score.
If lives reach 0 then display game over screen.

Until user clicks the ‘Quit’ button or game is over.

### Wireframe

![](https://github.com/kyjamccabe/Lennys-Ride/blob/master/Wireframe.PNG)