# Post Development

Here is everything that relates to the game after I have made the final version.

## Implications

### Legal

Every image I have used follows copyright laws and the terms of use stated on each of their websites. This is important as if I did not honor these laws, it would be considered plagiarism and I would be stealing another persons work.

Player - [https://elthen.itch.io/pixel-art-dwarf-sprites](https://elthen.itch.io/pixel-art-dwarf-sprites) - Free to use in commercial/non-commercial projects.

Coin - Drawn by me.

Rocks - [https://www.stockunlimited.com/vector-illustration/pixel-rocks_2021026.html](https://www.stockunlimited.com/vector-illustration/pixel-rocks_2021026.html) - Available for download for all creative projects.

Floor - Drawn by me.

Background - Drawn by me.

### Usability

Because the game is designed for 7 year olds, it is very important that my game meets the necessary usability implications. I can do this by making every part of the user interface easy to understand with labels, and also with the message box that shows up on game start.

One of the ways I made the game intuitive to play, is by ensuring that the controls make sense to a person who has no previous knowledge of what the buttons do, just in case they don't read the message box at the start. The right button is right, the left button is left, and the up button is jump, all of these inputs make sense as opposed to using something like WASD like other, more complex games do.

My message box outlines every mechanic of the game and exactly what to do on game start, I kept the language of this message box very simple due to the target demographic.

When the user gets to a place where they may not know what to do, I have put visible labels to tell them what to do. These show up in two occasions in my game. One for if the player presses start without entering their name, and another one for when the player gets hit by a rock telling them the restart button.

### Functionality

Due to the timer intervals and speed of movement in my game, along with some good values for jumping, my game is very smooth to play. The panel doesn't flicker and the movement isn't jittery. Jumping works like it should too.

I have debugged every feature of my game throughout it's development. Some notable bugs were: The player falling through the floor after jumping, the player disappearing after getting hit while in the air, and moving to the side while jumping even if nothing was pressed. All of these have of course been fixed, and in my extensive testing, I couldn't find any further bugs.

### Social

It is important to not create a game that could be insensitive or discriminatory to any groups of people.

Because the game is targeted at 7 years olds, I wanted to avoid typically negative ideas such as violence and swearing. If I had followed through with my plan of creating enemies that you could hit, that could be considered a social implication as it would show violence, however I didn't. The only living thing in this game is a dwarf, which could be seen a derogatory to short people in some way, but it would take some serious mental gymnastics to think of a cartoon depiction of a dwarf as offensive.

### Accessibility

My game is pretty simple, so it wouldn't be too hard for many people to play, no matter what they are dealing with. What should be considered most due to this is visual impairment/colourblindness. This is probably the impairment I have the most control over when it comes to making my game more accessible.

I have passed my form through a website that shows things through a colourblind person's eyes to see if it can be seen alright. all the results can be seen [here.](https://github.com/kyjamccabe/Lennys-Ride/tree/master/Colourblind%20checking)

### End User

The fundamental goal behind this project was to create a simple game that a 7 year old could enjoy.

I believe that I have successfully achieved this goal due to the factors outlined above, that make the game friendly, accessible, and fun for a 7 year old.

## Validation

My plan didn't hold up too well throughout the development of my game. My original plan had a few things that are now absent or have been replaced in the final version. These include enemies (replaced with coins), shooting, and lives (now one life). Apart from those things, everything checks out, I planned to have rocks, score, increased difficulty as the score increases, animation, and things to avoid coming from left to right.

## Usability testing

I will talk through this video as I need to show what I am doing on the keyboard.

[https://drive.google.com/open?id=1m73Hm_Ar4Foc5QydI9481Gr3jfbOtU3u](https://drive.google.com/open?id=1m73Hm_Ar4Foc5QydI9481Gr3jfbOtU3u)

I noticed I have missed some things in that test, I wasn't hit by rock2 and I didn't hit both sides of the form, I also didn't hold jump to check what would happen. I will not be talking in this video

[https://drive.google.com/open?id=108LE9uXfD8tDizs0Bd70goY_yThMyx_K](https://drive.google.com/open?id=108LE9uXfD8tDizs0Bd70goY_yThMyx_K)

When I held jump, I only jumped once, when I rapidly tapped it, I just did bunny hops. The sides of the panel work as intended and so does rock2. Rock2 looks a little different in this test because I wanted it all to be visible.

In both of these videos, I forgot to test the max characters of the text box, so I will make a video dedicated to just that.

[https://drive.google.com/file/d/1MBwJ_2VZtcAO3j7PBXwWEqL7Qmdpy4qg/view](https://drive.google.com/file/d/1MBwJ_2VZtcAO3j7PBXwWEqL7Qmdpy4qg/view)

I am holding letters here and it stops at 12 characters.

## User feedback

Here I will get someone to test my game and give some feedback on it. I don't know any 7 year olds, so I just settled for Daniel. Here is the feedback he has written

_Pros: Cool high score, I like how it recognizes my name, cool animation_
_Cons: Spelling mistake at start, ground doesn't move accordingly, Text box cursor doesn't lock during gameplay, ugly developer_

I have since fixed the spelling mistake, I am not sure how to lock the text box, it is however a pretty small issue, and I have since got a haircut.

## Explaining some of my decisions during game development

My game isn't true to it's planning, so here I will outline some of the decisions I made and why.

I am only using one life instead of a few as it makes the game a bit faster as you are not in one game for too long, my quick restarting compliments this.

I am not using enemies as they would be too difficult to code, as I would have to add attacking lest the player get trapped between a rock and an enemy, which isn't something I want to program or animate, it also has implications of violence. I am using coins instead as they add a risk/reward factor and are much easier to program.

I am using arrow key movement as they are more intuitive than something like WASD, and mouse movement would fit my game due to the jumping physics.

***
As far as I know, the game is now complete and bug-free. I'm sure there are some bugs still, but my testing couldn't find them.