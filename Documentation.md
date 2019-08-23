# Documentation

Here I will document each step of the process with reasoning.

## Version 1

This version is the baseline for my game. I have created and designed the form along with a few sprites for the player and different rocks. I don't have sprites for the enemies because i'm not sure what they should be.

![](https://github.com/kyjamccabe/Lennys-Ride/blob/Version-1/FrmRide/FrmRide/Documentation/V1_Form.PNG)

This form design is very basic, I haven't added a background image for the panel or form and the layout is still up for change. It differs from the wireframe in that the start and stop buttons are buttons instead of in a menu strip and are located at the bottom left of the page instead of the top right. This change was mostly stylistic, but it could help people who play the game see where the buttons are better. I think the choice of font on the title and labels fits the theme of the game quite well (this theme being caves) while being easily readable, I found it better than the alternatives that I could see, although I didn't do a very thorough look as it doesn't matter too much. The text could be aligned a small bit better but again, it doesn't matter too much. I am using just the panel to display the game as that allows the areas on the right and the title without intruding on the gameplay that is just contained in the panel.

![](https://github.com/kyjamccabe/Lennys-Ride/blob/master/FrmRide/FrmRide/images/player.png)

This is the player sprite, it is a simplistic dwarf. I originally took this from a website that gave permission to use the sprite ([https://opengameart.org/content/pixel-art-dwarf-sprites](https://opengameart.org/content/pixel-art-dwarf-sprites)). I then made some small adjustments to fit my game such as making the background transparent and adjusting the size.

![](https://github.com/kyjamccabe/Lennys-Ride/blob/master/FrmRide/FrmRide/images/rock1.png)
![](https://github.com/kyjamccabe/Lennys-Ride/blob/master/FrmRide/FrmRide/images/rock2.png)
![](https://github.com/kyjamccabe/Lennys-Ride/blob/master/FrmRide/FrmRide/images/rock3.PNG)

These are the 3 rock types that will come at you from the ground. I'm using 3 of them to give some variety as just one would feel repetitive. I still haven't made the sprite for the air enemies as I don't really have a good idea as to what they should be. My next steps are drawing the sprites on the form.

## Version 2

In this version I drew the player on the form and made it move using the arrow keys. There are still inputs I haven't made such as jumping and attacking. I haven't made the attack input because I would need to add enemies to test it, which I'm not up to yet, and I haven't made jumping because I need to figure out how to program it. First I made a class by the name of Player and declared variables for position, size and the image.

![](https://github.com/kyjamccabe/Lennys-Ride/blob/master/Documentation/V2/draw3class.PNG)

Then I set these variables to values. x = 10 means the starting position for the player sprite is 10 pixels from the left side of the panel (this may change as I add a ground to the panel), y = 300 means the sprite starts 300 pixels down from the top of the panel. The width and height values are self explanatory, they are the width and height of the sprite. player = Image.FromFile("player.png") sets a player function to the image I want for the player sprite, so I can easily call upon it and playerRec just makes a new rectangle that the sprite is inside and the same place as the sprite itself.

![](https://github.com/kyjamccabe/Lennys-Ride/blob/master/Documentation/V2/draw4class.PNG)

I declared a graphics object as g at the top of the form's code, then I created a Player object called player. So we say that when we create player, our new object, we are creating an instance of the Player class)

![](https://github.com/kyjamccabe/Lennys-Ride/blob/master/Documentation/V2/draw1.PNG)

I then made a function to be called upon when I want the planet to be drawn.

![](https://github.com/kyjamccabe/Lennys-Ride/blob/master/Documentation/V2/draw5class.PNG)

Finally I got the graphics used to paint the sprite and used the drawPlayer method in the pnlGame paint event

![](https://github.com/kyjamccabe/Lennys-Ride/blob/master/Documentation/V2/draw2.PNG)

Those are the steps I used to paint the player sprite on the game panel. I used the graphics method instead of a picture box as I understand it better and there are tutorials for it in student shared. 

Moving the sprite was easier to program. First I created a string variable (move) and two booleans (left and right).

![](https://github.com/kyjamccabe/Lennys-Ride/blob/master/Documentation/V2/variables.PNG)

Then I turned KeyPreview on on my form and created a keydown and keyup event. When the user presses the left/right arrow keys, the assigned bool will change to true, and when it is not pressed, the bools will be false.

![](https://github.com/kyjamccabe/Lennys-Ride/blob/master/Documentation/V2/movekeys.PNG)

I then put a timer on the form and set the interval to one as that is what gave me the smoothest movement. I then made a tick event. In this event I made two if functions, both fire when the corresponding bools are true, they the make the string equal left or right, then called upon another function I made called movePlayer. Outside of the if statements is pnlGmae.invalidate to refresh the panel each time the timer ticks so the movement can be displayed.

![](https://github.com/kyjamccabe/Lennys-Ride/blob/master/Documentation/V2/timermove.PNG)

This is the movePlayer function. It first moves the players rectangle to the x and y point, it then checks if the string = left or right. Inside those statements are checks for if the player is moving outside the boundaries of the panel, then moves them back into a set position inside the panel. If they are not moving outside the boundaries then the x value will change by 5 depending on the arrow key pressed.

![](https://github.com/kyjamccabe/Lennys-Ride/blob/master/Documentation/V2/move2.PNG)

## Version 3

This version consisted of doing things that I missed in other version, specifically adding jumping and making an enemy sprite.

First I made a few variables for the jumping, two bools and two ints.

![](https://github.com/kyjamccabe/Lennys-Ride/blob/master/Documentation/V3/variables.PNG)

The only thing I added here was in the keydown function, I made jump = true when the player presses up on the keyboard. I didn't add a keyup event to make it false like all the other keydowns and I will explain next.

![](https://github.com/kyjamccabe/Lennys-Ride/blob/master/Documentation/V3/keydown.PNG)

Then I added some code into the timer tick event. Everything after if(jump == true) is what I added. First move = "jump" makes the move string which I added previously to jump, this is for ease of movement and isn't used elsewhere as the move variable is only used in the player class, but this is in the form code because I just found it easier. Before I added move = jump, if the player jumped while standing still, the character would still move in a direction in the air (the direction that they last pressed) this is because nothing changed move to equal something that isn't the direction that the player has pressed, so I just made it equal jump. Next I set a function to go whenever NotOnGround = true (which is when the player is above what I have set as the ground (300) as seen from the next if statement). This function makes Yspeed go down by what I have set as gravity each time the timer ticks, to make for smooth deceleration as the player goes up and acceleration as the player goes down. Then I set the players y value to go with whatever Yspeed is at the time, which means it goes up as Yspeed is positive and down as it is negative, then resets to 20 when the player hits the ground, while making jump = false, I did it here instead of in keyup as all of this only happens when jump = true, and when the player releases the jump button, jump would equal false, leaving the player mid jump, instead jump only equals false when the player hits the ground, so they do not jump repeatedly. I called to the moveplayer function after every step as that is what draws the movement on the panel and makes it work correctly.

![](https://github.com/kyjamccabe/Lennys-Ride/blob/master/Documentation/V3/jump.PNG)

Finally I made a now have an enemy sprite, it is a simple looking bat as that is something that flies that also fits the cave theme.

![](https://github.com/kyjamccabe/Lennys-Ride/blob/master/FrmRide/FrmRide/images/enemy.png)

## Version 4

In this version I have added a few things, while reverting on a few of my decisions. The enemy sprite that I just had is now useless, as I have decided against enemies in favor of coins, which is now the only way you can increase your score. I used this instead of the planned option of your score increasing every time you hit an enemy. I  went back on the enemy idea mostly due to time constraints as with the planned option, I would have to program and animate the player hitting the enemy with their axe, but now all I had to do was program a collision, score increase, and movement. I chose the coin because I knew the removal of enemies could make the game very easy, so I added a risk/reward factor that could potentially kill the player if they are unsuccessful, but rewards them with score. I also added lives in this version but later removed them as I found the game was too easy. This change is going to be rethought later in the games development when I add things like speeding up as you get more score.

This is the sprite I am using for the coin, just because it is pixelated and looks like a coin.

![](https://github.com/kyjamccabe/Lennys-Ride/blob/master/Documentation/V4/coin.png)

I first added the rocks. The class for the rocks is very similar to the players class, with the exception of the function that moves the rock (moveRock). In this function I made an if statement checking if the rocks x value is equal or lower than -50, which is just off the left side of the panel. This ensures that the player can't see the rock teleport to the right of the panel. I made the rock teleport to x 500 + a random number between 100 and 600, so they aren't equally spaced every time, that would get quite boring. If the rock is above -50, it just moves from right to left at a value of 5. I have to improve this later on, it only uses one rock type and can only have one rock on the screen at a time.

![](https://github.com/kyjamccabe/Lennys-Ride/blob/master/Documentation/V4/rockclass.PNG)

The coin class is a copy paste of the rock class with a different name, I also added an if statement checking if the coin is a bit off the right of the form, it then sets a y value of 200 + a random number from -10 to 10, for more variety. 

![](https://github.com/kyjamccabe/Lennys-Ride/blob/master/Documentation/V4/coinclass.PNG)

I added a second timer to my form, it has an interval of one like tmrPlayer, I could potentially make tmrPlayer tmrGame and merge the two timers for cleanliness, but that isn't very high priority. In the tick event for the timer, I first called to moveRock and moveCoin (I put both in the same timer since a tmrCoin would be identical). The functions are outlined above. I next made an if statement checking if the rock and the player collide. If this passes, both the timers stop. This sets up for the creation of a game over event later in development. Next I made an if statement checking if the player intersects with the coin, which it then adds 1 to the score integer, displays the value of score on a label and resets to a relatively random position.

![](https://github.com/kyjamccabe/Lennys-Ride/blob/master/Documentation/V4/tmrrock.PNG)

## Version 5

This was quite a big version. I added different rocks, difficulty progression, and made the forms design a bit better.

The buttons were the easiest part. I simply added click events to the buttons that were on my form for the whole time and made them start and stop the timers depending on what button you click.

![](https://github.com/kyjamccabe/Lennys-Ride/blob/master/Documentation/V5/buttons.PNG) 

The second type of rock I have is the tall rock found on the top of the page. The code is pretty much identical to the other rock, with the exception of its dimensions and spawn range. I made the range of values it can spawn different so they don't spawn close to each other every time like it did in my testing. While trying to add this rock, I attempted to make it random if it spawned, with a random number generator, however it didn't work and I'm not sure why, so I just made them spawn in different locations. This has is advantages however, before the random rock would appear in place of the old one, meaning only one rock could appear on screen at a time, now it is random as to whether that happens. I do have to discard the third wide rock sprite that I planned on using at the start however, as that would mean there is too many things to dodge.

![](https://github.com/kyjamccabe/Lennys-Ride/blob/master/Documentation/V5/rock2.PNG)

For the difficulty progression, I made a private void called speed. In here, I make the two rocks speed up by 2 every time the player increases their score by 5. I did this in a new function so it doesn't clutter the timer.

![](https://github.com/kyjamccabe/Lennys-Ride/blob/master/Documentation/V5/speed.PNG)

This is where speed is called to, along with some code for the second rock.

![](https://github.com/kyjamccabe/Lennys-Ride/blob/master/Documentation/V5/rock2timer.PNG)

This is a screenshot taken after I have been hit. The background and floor have been added. They are of the cave and pixel theme. The look of my game is a bit rough, as the y values of the objects haven't been adjusted to fit with the floor.

![](https://github.com/kyjamccabe/Lennys-Ride/blob/master/Documentation/V5/formdesign.PNG)

## Version 6

In this version I added a reset button, programmed the name textbox, added high scores, and slightly changed the design of my form.

When the player dies, they can now reset the game without closing and reopening the form by pressing R. First I made a reset bool that turns true when r is pressed and false when it is not, the keydown is for if the player presses r when entering their name, I don't want reset to be true throughout the whole game.

![](https://github.com/kyjamccabe/Lennys-Ride/blob/master/Documentation/V6/resetbutton.PNG)

I made a new timer that activates in the cases that the other timers deactivate. This timer checks if both of the other timers are deactivated first, which isn't really necessary, but its just a precaution to stop the player resetting when they aren't dead, it then makes a label show called label restart, which prompts the player to press r to reset. It then checks if reset is true, which only happens if r is pressed, then it calls to my restart function.

![](https://github.com/kyjamccabe/Lennys-Ride/blob/master/Documentation/V6/tmrReset.PNG)

This function just reverts everything to their original position. I did this instead of automatically closing and reopening the form through a button press with Application.Restart() as this method is much faster and it doesn't show the message box every time someone restarts, which is quite necessary as my game only gives the player one life at a time, making the games easy to lose. It also allows me to create a high score mechanic, as if I used the other method, there would be no way to save the score. 

![](https://github.com/kyjamccabe/Lennys-Ride/blob/master/Documentation/V6/resetvoid.PNG)

I have now programmed the text box that has been on my form since I started, starting by giving it a max length of 12. I have two events for my text box, one for key press and one for text changed. I would like for them to be in one text changed event, but they have different commands (notice KeyPressEventArgs vs EventArgs). The KeyPress event simply stops any non letter characters from being entered into the text box. It does not show any error message as the reward to effort ratio isn't very good, it could mean I have an issue with clarity in why the players numbers or special characters aren't shown, but I think it's pretty clear that you can just use letters. The text changed event makes a bool called text true, and clears the error message that appears if the user presses start without entering a name.

![](https://github.com/kyjamccabe/Lennys-Ride/blob/master/Documentation/V6/keycheck.PNG)

This is what the error message looks like, I may change the colour to make it more visible.

![](https://github.com/kyjamccabe/Lennys-Ride/blob/master/Documentation/V6/formerror.PNG)

This is the code for the start button. It checks if the text bool is true (which happens when text is in the textbox) and starts the timers, it also make the text box read only as when the player pressed r to reset, it would enter in the text box. If text is false, the error label's text is changed from nothing to "Please enter text", so the user is prompted as to why the game is not starting.

![](https://github.com/kyjamccabe/Lennys-Ride/blob/master/Documentation/V6/startbuttontextcheck.PNG)

I added the high score system as I felt like the player entering their name was pretty useless and an unnecessary process, so I gave it reason. This mechanic is entirely programmed in the cases for when the player is hit with the rock. First it checks if score is greater than my new int variable highscore, then it changes a labels text from nothing to the name the player entered, then the high score.

![](https://github.com/kyjamccabe/Lennys-Ride/blob/master/Documentation/V6/rocks.PNG) 

This is what the form looks like with the reset label and the high score showing. I have also replaced the start and stop buttons with a menu strip. This is because I had a problem with the arrow keys moving focus between buttons instead of the player, so I just removed the buttons.

![](https://github.com/kyjamccabe/Lennys-Ride/blob/master/Documentation/V6/resethighscore.PNG)

## Version 7

This will most likely be the final version of my game. I just fixed a few bugs and added animation. I would like to have had the picture box on the bottom be scrolling to make for a running effect, but I didn't know how.

Creating the animation was a pretty long process. I got all the frames done, then I started on the code. I first made an array in the player class called images to change between the images. With an int count to denote what image the array is on.

![](https://github.com/kyjamccabe/Lennys-Ride/blob/master/Documentation/V7/imagearray.PNG)

I then made two functions in the player class anim1 (which is called to the form constructor) and anim2 (which is called to when tmrAnim ticks). Anim1 sets images to whatever is the next one, since the images are named walk1.png, walk2.png and so on, each number inbetween walk and .png calls to an image. Anim2 sets the player image to whatever images is, which is one more each time tmrAnim ticks due to count++, then resets count to one so the animation loops.

![](https://github.com/kyjamccabe/Lennys-Ride/blob/master/Documentation/V7/animation1.PNG)

I fixed a few problems I had with my game too. First I disabled the start button when the player gets hit, this is because the player could previously press start after they got hit to make for a weird interaction where the timers would start and stop until the player isn't touching the rock.

![](https://github.com/kyjamccabe/Lennys-Ride/blob/master/Documentation/V7/startbuttondisabled.PNG)

The next bug was weird. When the player got hit while in the air, they would reset then fall through the floor. To fix this I made a new bool which I simply called bugfix. This switches on while the player is in the air and off while the player is on the ground.

![](https://github.com/kyjamccabe/Lennys-Ride/blob/master/Documentation/V7/bugfix.PNG)

I then made an if else statement in the reset function. I found that the timer didn't have enough time to tick when the player reset, thus making them fall through the floor as jump is true, meaning gravity is acting on the player. when bugfix = true (which is when the player is jumping) and the game resets, the player is put at y 200, so the timer can keep up and the player can land on the ground.

![](https://github.com/kyjamccabe/Lennys-Ride/blob/master/Documentation/V7/bugfixbool.PNG)

This will be the last documented version as any changes made after this will be minor and too tedious to document. I may change the look of some things and comment on my code. The master branch is my final version.