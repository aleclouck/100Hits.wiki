Game Design Document Template
 
The following is an outline of a game design document.  It is required for large digital games

1.	Title
Information here should include something similar to the following:
“Name of Game” Design Document
One liner such as “The Ultimate Racing Game”
All work Copyrighted ©2006 by Your Company Name/School
Written by Your Name(s)
Version # 2.10
Tuesday, November 06, 2018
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
This is a brief explanation of the history of this document.  In this paragraph describe to the reader what you are trying to achieve with the design history.

Information here may include something similar to the following:

Version 1.10

Version 1.10 includes some tuning and tweaking performed after making the initial pass at the design.  Changes included:

1.	Rewrote the section about what systems the game runs on.
2.	Incorporated feedback from the team into all parts of the design; however no major changes were made.
3.	Etc

Version 2.00

Version 2.00 is the first version of the design where a major revision has been made.  This followed initial playtesting basically using this document (plus a few additions) as the prototype.  These large design decisions are now reflected in this document.

Included in the changes are:

1.	Pairing down of the design scope. (Scope, not design)
2.	More detailed descriptions in many areas, specifically A, B and C.
3.	Story details.
4.	World layout and design.

Version 2.10

Version 2.10 has several small changes over that of version 2.00.  The key areas are in many of the appendixes.

Included in the changes are:

1.	Minor revisions throughout entire document.
2.	Added “User Interface Appendix”.
3.	Added “Game Object Properties Appendix”.
4.	Added concept sketch for world.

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
The document should start out with, if possible, a short piece of fiction that sets the mood and gives the “feeling” for the world.  It should introduce the reader to what challenges the game holds.
Here is the lore of the game:
In a world controlled by the gods, where war and violence continue to plague communities and populations, the gods decided to intervene and curse those who incite or engage in such acts. The curse will limit how often a victim can engage in such violent attacks while boosting their overall strength. The victim starts off with 100 total attack points, or hit points, known as HP. Once their HP reaches 0, their life will immediately end. However, by killing other cursed victims, the victor can take whatever HP the loser has left and add it to his own. 


5.	Defining the Game
Describe what the game is.  It should be written so clearly and succinctly that it does not leave any vagueness what the game is about.  It should describe the world, the gameplay, core mechanics, and what motivates the player.  Consider the following examples.

Pac-Man:  An arcade game featuring a single joystick for controls where the player directs the protagonist, Pac-Man, to clear levels of mazes of dots by eating these dots.  The enemies of our hero are four cute pastel-colored ghosts that will eat our hero unless our hero is under the influence of the big power-up dot.

Doom:  A first-person shooter played on the PC platform, where the player controls a space marine in a 3D environment against a horde of bizarre monsters.  The player has a configurable set of controls taking advantage of the keyboard, mouse, or joystick.  The gameplay is action based with no strategic or role-playing elements;  instead the game depends on bleeding edge technology providing a rush of adrenaline through its aggressive attention to carnage.  Single-player mode will provide three episodes of missions against an increasingly horrible cast of monsters and scary settings; the multiplayer mode will feature an unprecedented level of player-to-player combat.

For descriptive purposes, types of games include (but are not limited to)  

•  Misc. board games
•  Arcade/Pinball 
•  First person shooter, FPS (DOOM) 
•  Third person shooters 
•  Role playing games, RPG (Leisure Suit Harry) 
•  Real-time Strategy (RTS)
•  Real-time Tactical (RTT)
•  Flight simulators 
•  Racing 
•  Sport simulators 
•  Strategy games (real-time or turn based) 
•  GOD games (Popoulos) 
•  Puzzle games 
•  Adventure

Instead you may want to use game genres such as
•	Action – Frantic button pushing (reaction speed, experience)
•	Adventure (including RPG) – The story matters (surprise, emotions)
•	Strategy – Nontrivial choices (insight, cleverness, experience)
•	Simulation (Vehicles, Management, Construction) – Optimization exercises (insight, experience)
•	Puzzle – Hard analytic thinking (cleverness)
•	Competition (Sports, Online) – Beat the other (human) players
•	Toys – Software to have fun with (surprise)
•	Education – Learning by doing
Platforms may include PCs, handhelds, Xbox, Playstation 2, Gamecube, WII, etc.

Our game is a Hack n Slash game in which the player’s attack and block take health to do, but you get health back from killing. The game will be fast paced and very strategic, the player must think quickly and efficiently about every move they make so is no to lose too much health and die.
Platform: PC

6.	Core Gameplay
This section should fix the vision and feel for the gameplay.  

Main Game View:  Define the main game view of the game.  Include a sketch.  Is it 2D, 3D, board, or isometric?  Is it an interior or exterior world.  How far does the view need to extend?  For exteriors, is it primarily rendering hills and trees, a racetrack, a city, etc. 

Core Player Activity
Detail the key interaction between the player and the game.  What are the rules? What does the player do?  What is the key interaction? E.g., pilot a spaceship, drive a racecar, organize an army, maneuver a character through a 3D space, etc.  If appropriate, document the interactions between the player and the game.

In-Game User Interface
Working outward from the view and the core activities, what are the other user interface items visible on the main display?  E.g., health, time, mana, distance to target, radar, map, etc.  Create a diagram or mockup for each display item. 

Main Game View: 
3D, 3rd person view, exterior world, post-apocalyptic city.

Core Player Activity:
Move the 3D character around try not to get hit, sword slash with left mouse button and block with left mouse button, you can also dodge. All actions except normal movement costs health. The goal of the game is to survive.

In-Game User Interface:
Health bar, Wave number.


7.	Contextual Game Play
Detail the rest of the game mechanics that were too deep to discuss in the core gameplay section.

Shell Menus
Most digital games have shell menus for creating characters, upgrading cars, reviewing inventory, selecting spells, viewing how many stars or crystals have been collected, and so on.  Now is the time to create a mockup of the shell menus complete with all the displays and buttons.

It is also important to create a flow map showing the relationship between all the menus – how the player may navigate between the activities in the game.


Nuts and Bolts of Game Mechanics
Now is the time to talk about how much horsepower that engine will develop, how many marines that transporter can transport simultaneously, how many charges are in your magic wands, how fast the characters move.  Detail every thing you can of the game mechanics.  This section should be replete with spreadsheets, charts, and diagrams.

Tutorial Mechanics
Many big games have tutorials.  Discuss your philosophy when approaching the tutorial content, discuss what you want the player to learn here, and discuss what activities you will employ to reinforce what the player is taught to make for a smooth transition into actual gameplay.  This can be a way of introducing your player to the game.

Consciously decide what controls and game mechanics you are going to directly cover in your tutorials and what material you are leaving for the player to learn over time as they master the game.  Keep in mind the goal of the tutorial is not to teach everything in the game; rather the purpose of the tutorial is to get the player into playing the game successfully and without frustration as quickly as possible.

Multiplayer Mechanics
For those games that have a multiplayer component:  What flavor?  Will you support LAN play for PC games in the office or home LAN environment?  Will you feature online matching via GameSpy or Microsoft’s Gaming Zone?  If massively multiplayer role-playing game, then the multiplayer feature set should be documented.

If the multiplayer menus were not covered in the shell section, then they should be detailed here.  Write down the functionality of each of the buttons and describe the player’s choices.  Also detail the technical requirements of the multiplayer feature set that the technical design will need to address.  How many players will your game support?  Are these players simultaneous, concurrent players as in a Quake game? Or are the players residing in a hybrid system like Starfleet Command’s online campaign that is capable of supporting hundreds of players where the battles are played out in smaller sessions of up to six players each?

Create diagrams documenting these activity flows.  Will your game support the historic modes of multiplayer such as serial, modem-to-modem, or even hot seat?

On the console side, multiplayer games have often used multiple controllers.  Will your console game have multiplayer gameplay?  Will you split the screen?  Will you hot seat between players?

Shell Menus:
Main menu to start the game and change options
Nuts and Bolts of Game Mechanics:
The game will have a lot of enemies coming at you at once. The player will be surround from all sides. The player will have a doge and a block to defend himself with, both of which uses health (but not nearly as much health as getting hit). The play can attack by slashing his sword but will also require some health to do. And upon the death of certain glowing enemies give back health. They player will have to kill as skillfully as possible to stay alive. The players attack speed is quite fast and the enemies attack speed varies depending on how big they enemy is.
Tutorial Mechanics:
I don’t like games that tell you this button does this, this button does that and you can do this, this game will have seamless levels that you will just learn as you go.
Multiplayer Mechanics:
NA


8.	Talk Story
The game designer should elaborate on the world they have created.  Roll out the graph paper, character sheets, and scripts for the cut scenes!

Detail the world; what is the relevant history of the world?  Draw a map of the world the player will explore  Use maps for fantasy games, ship blueprints, oceans of the world, etc.  This obviously depends on the genre of your game.  

Character Backgrounds
The character background section is also game dependent.  All games have characters; it is just the concept of what a character might be that is stretched a bit in some genres.  For example, role-playing games, action-adventure, and plat formers would all have a section that is write straightforward in its representation of characters, with sketches of how they look and text describing their behavior and attitude in the game.  Include all of the game mechanics stats that correspond to this character such as attributes and inventory.  Include references to where and indicate what type of character this is: protagonist, playable, non-player, antagonist, or boss monster.  The cars in a racing game should be considered to be the characters.  Perhaps the combat units are the characters. 


Level, Mission, and Area Design
Often a game is broken down into levels, missions, areas, tracks, episodes, decks of a ship, or some other manner of location partition.  To document a level either detailed writings supplemented with sketches or large-scale fantasy maps or with detailed blueprints scaled to ten foot corridors.

In any case, good detail is important:  talk about the colors, the textures, the lighting, what the sky looks like.  What are the sounds that are present in this area?  What are the characters?  Detail each trick, trap, challenge, or feature in the level design.  It generally takes more than one pass.

Explain your campaign structure; show a flow diagram that relates your areas to each other.  Is it linear?  That is, can the player proceed through your levels along only one path, or can the player wonder about without any direct purpose.  Diagram this flow.

Declare the purpose of the area; is it a key hub area that the player will visit often or is it a bonus area or is it a part of the user interface?  Discuss how the level may be reused.

Cut Scene Descriptions
If you employ cut scenes, then write the scripts for these cut scenes.  While there is no standard format for the description of a cut scene, there are two important components: a story board and a script.

The storyboard is a key frame-by-frame visual design of the cut scenes that reads much like a comic strip.  This is a critical design document for both communicating with the artists who will create the level and for achieving buy-in from the project stakeholders.

The script should follow standard movie script formatting guidelines.  

With this section complete, no reader should have any large questions or vagueness about the world and cast of characters in your game design.  The reader should also have a strong understanding of what challenges the players will face as they proceed through the game structure.

Set in modern day America, our main protagonist, (insert player input here), is an avid fighter and is considered the strongest in the city. In a society where fighting is shunned, our main protagonist will do what he must. He doesn’t fight aimlessly. He does it so he can protect is little sister and provide a decent living for her. One day a mysterious person decided to pick a fight with him. When our protagonist engages, he realizes something was off. The stranger had a tattoo with numbers surrounded by some design. And when the stranger strike a blow, the number went down. However, the protagonist continues fighting and the gods took note of what was going on. They placed a curse on him rendering him paralyzed for a while. While then, the mysterious stranger took the little sister and fled.
After realizing what was going on, the protagonist has been cursed, with a tattoo on his right arm signifying his current number of HP. Now, in a journey to find his little sister and the identity of the mysterious stranger, the protagonist must maintain his HP by limiting fights. However, it won’t be easy as other cursed victims are after him for some reason.
The levels are structured so it is an open world. The protagonist will travel city to city, country to country to find his little sister. There will be a set amount of cities placed in different countries the protagonist can travel too. The levels will be open enough to allow fighting. There will be side quests that will pop up in the city. However, main story missions are placed in certain parts of the cities. The player unlocks more cities to explore when he completes certain story missions. 

9.	Assets
This section’s format is really particular to your game’s genre and method of constriction.  Initially, before the technical design stage, you only need to jot down the assets that come to mind in each section.  This will change and depends on the platform limitations and experimentation.

In any case the following categories of assets should be listed in this document.

2D Sprites or 3D Models
If you’re game features moving bits of eye-pleasing pixels, write up the list of such assets in a spreadsheet and include columns for attributes that are specific to your game’s design and technical requirements.

Missions, Levels, or Areas
List the missions, levels, or areas to be created for the game.  Indicate game-specific parameters such as size, priority, or placement in a hierarchy of locales.

Voice
It will be way too early to document this section in the early phases of game design; however, strong description of the voice actors required can be detailed early in the project.  As production roles along, maintain this section to prevent a panic workload when it comes time to record the voice.

Key Framing and Motion Capture
If the game features human characters moving about, then you might require motion capture or you can use key framing to animate your characters.  List the characters and the required moves for each character.  Maintain the list during production.



Sound Effects
Sound effects are elusive critters to nail down early in the game design document.  Mentally walk through the mission/level/area section of your game design document and listen to what you hear as ;you walk.

Music
Games often feature music.  In this section, list the various tracks you will require to help set the mood of the game.

Special Effects
This is a sort of catchall category that is specific to your game’s genre and technical implementation.  List weapon effects, astronomical features, explosions, magical effects, etc.

Note:  Much of the material for this document came from “Game Development and Production”, by Erik Bethke, plus “Introduction to Game Development” edited by Steve Rabin, and “Rules of Play - Game design Fundamentals” by Salen and Zimmerman.


Enemy model/Player from: 
 


http://tf3dm.com/3d-model/low-poly-character-rigged-47686.html 

Enemy Weapons and Player weapon: made by David
Terrain: made by Alec
Girl: modified by Unity asset by Lowel
Animations: by Lowel
