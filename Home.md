Game Design Document
 
1.	Title
100 Hits
Make it count
All work Copyrighted ©2006 by Staby Staby Studios/ UC Channel Islands 
Written by Alec Louck, Lowell  Batacan, David Guyadeen
Version #0.03
Tuesday, November 06, 2018

2.	Table of Contents
i.	Title
ii.	Table of Contents
iii.	Design History
iv.	Short Narrative
v.	Defining the Game
vi.	Core Gameplay
vii.	Contextual Game Play
viii.	Talk Story
ix.	Assets

3.	Design History
Version 0.01

Version 0.01 includes getting started with a base character controller from the asset store

1.	Got the free ThirdPersonControlObitCam project as a jumping off point for making the game

Version 0.02

Version 0.02 includes adding terrain and adjusting world

1.	Created terrain
2.	Added terrain
3.	Moved terrain to y=0
4.	Removed box enclosure

Version 0.03

Version 0.03 includes getting enemy models done and enemy ai movement.

1.	Programed A* pathfinding for enemies
2.	Created and added enemy models
3.	Enemy models still need to be split into 3 separate models
4.	Created enemy spawners

Version 0.05

Version 0.05 includes getting enemies to attack and move reliably
1.	Enemies move closer to player then wait at set distance from player to attack
2.	Fixed glitchy floating enemies
3.	Added enemy attack animations

Version 0.06

Version 0.06 includes getting animations for enemies
1.	Added more enemy animations such as more attacking and walking animations
2.	Added player attack animations

Version 0.07

Version 0.07 includes getting hitboxes for all enemies and player + attackboxes for each
1.	Added attackboxes for player attacks and hit boxes for enemies
2.	Added hitboxes for player and attackboxes for enemy attacks

Version 0.08

Version 0.08 includes getting the enemy health system to work and player health/UI working
1.	Added player health bar to screen and functionality where whenever the player swings the player loses health and added wave counter to UI
2.	Added enemy death in 2 hits for giants
3.	Added wave system to spawning

Version 0.09

Version 0.09 includes getting enemy visual representation about who gives health back to player on death
1.	Add enemy certain enemy on death gives health back to player
2.	These enemies are called demon enemies and they now glow red
3.	Added girl model for end

Version 1.0

Version 1.0 includes getting enemies to do damage to player and end goal
1.	Enemies do damage to player
2.	At the end spawn sister and on collision with sister game ends

4.	Short Narrative
Here is the lore of the game:
In a world controlled by the gods, where war and violence continue to plague communities and populations, the gods decided to intervene and curse those who incite or engage in such acts. The curse will limit how often a victim can engage in such violent attacks while boosting their overall strength. The victim starts off with 100 total attack points, or hit points, known as HP. Once their HP reaches 0, their life will immediately end. However, by killing other cursed victims, the victor can take whatever HP the loser has left and add it to his own. 


5.	Defining the Game
Our game is a Hack n Slash game in which the player’s attack and block take health to do, but you get health back from killing. The game will be fast paced and very strategic, the player must think quickly and efficiently about every move they make so is no to lose too much health and die.
Platform: PC

6.	Core Gameplay
Main Game View: 
3D, 3rd person view, exterior world, post-apocalyptic city.

Core Player Activity:
Move the 3D character around try not to get hit, sword slash with left mouse button and block with left mouse button, you can also dodge. All actions except normal movement costs health. The goal of the game is to survive.

In-Game User Interface:
Health bar, Wave number.


7.	Contextual Game Play
Shell Menus:
Main menu to start the game and change options
Nuts and Bolts of Game Mechanics:
The game will have a lot of enemies coming at you at once. The player will be surround from all sides. The player will have a doge and a block to defend himself with, both of which uses health (but not nearly as much health as getting hit). The play can attack by slashing his sword but will also require some health to do. And upon the death of certain glowing enemies give back health. They player will have to kill as skillfully as possible to stay alive. The players attack speed is quite fast and the enemies attack speed varies depending on how big they enemy is.
Tutorial Mechanics:
I don’t like games that tell you this button does this, this button does that and you can do this, this game will have seamless levels that you will just learn as you go.
Multiplayer Mechanics:
NA


8.	Talk Story
Set in modern day America, our main protagonist, (insert player input here), is an avid fighter and is considered the strongest in the city. In a society where fighting is shunned, our main protagonist will do what he must. He doesn’t fight aimlessly. He does it so he can protect is little sister and provide a decent living for her. One day a mysterious person decided to pick a fight with him. When our protagonist engages, he realizes something was off. The stranger had a tattoo with numbers surrounded by some design. And when the stranger strike a blow, the number went down. However, the protagonist continues fighting and the gods took note of what was going on. They placed a curse on him rendering him paralyzed for a while. While then, the mysterious stranger took the little sister and fled.
After realizing what was going on, the protagonist has been cursed, with a tattoo on his right arm signifying his current number of HP. Now, in a journey to find his little sister and the identity of the mysterious stranger, the protagonist must maintain his HP by limiting fights. However, it won’t be easy as other cursed victims are after him for some reason.
The levels are structured so it is an open world. The protagonist will travel city to city, country to country to find his little sister. There will be a set amount of cities placed in different countries the protagonist can travel too. The levels will be open enough to allow fighting. There will be side quests that will pop up in the city. However, main story missions are placed in certain parts of the cities. The player unlocks more cities to explore when he completes certain story missions. 

9.	Assets
Enemy model/Player from: 
 


http://tf3dm.com/3d-model/low-poly-character-rigged-47686.html 

Enemy Weapons and Player weapon: made by David
Terrain: made by Alec
Girl: modified by unity asset by Lowell
Animations: by Lowell