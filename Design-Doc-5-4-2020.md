# Project Description
This game design document describes the details for a 2.5D overhead management game where actors are controlled indirectly to facilitate the building of a rocket.

You are the Master AI in charge of the systems, sub-AI's and personnel in WhiteCliff, the largest self sustained private Lunar Colony. WhiteCliff has been contracted by the US government to construct and launch a new experimental spacecraft, and its launch window is in one Lunar Day. Your goal is to make sure the final components are installed onto the space ship and that it is launched on time. An easy enough task for an AI of your caliber, but complications will soon arise once a peculiar sample from the lunar surface is discovered... 

1. Characters
2. Story
2.1. Theme
3. Story Progression
4. Gameplay
4.1. Goal
4.2. User Skills
4.3. Game Mechanics
4.4. Items & powerups
4.5. Progression & Challenge
4.6. Losing
5. Art style
6. Music & Sounds
7. Technical description
8. Marketing & Funding
8.1. Demographics
8.2. Platforms & Monetization
8.3. Localization
9. Other ideas

This is just the index. You can put everything that comes to mind, we already added the sections that found most useful and come up in almost every game we designed

## 1.	Characters 

The Master AI is the player's avatar, and is responsible for managing other AIs.  As the Master AI, your job is to oversee (and if needed, repair) the critical systems keeping WhiteCliff operational, assign directives to the various AI's and the machines and personnel under their command, and take manual control of systems like Doors to either lock individuals in or direct others elsewhere. 

AIs are responsible for various tasks throughout the base and are directly controllable by the Master AI.

Workers are humans that can be given tasks but not directly controlled.  They are divided up into Scientists, Security, Engineers, and Nonessentials (administrators, cooks, etc).

Function of each type of person-
* Scientists - Create parts needed for spaceship, research aliens, 
* Security - Force open doors, fight aliens and marines 
* Engineers - synthesize parts, improvise weapons, repair systems in WhiteCliff
* Nonessentials - pure cannon fodder :D 

Functions of lesser AIs-
* Hold cameras to give sight.
* ???

Intruders are alien antagonists that humans morph into when exposed to the mined fragment. They kill humans, damage equipment, and lay nests. Their goal appears to be to take over the facility, but their active sabotaging of equipment may hint at both intelligent intent and an ulterior motive.

Function of each type of Intruder-
* Nestlings - Infect personnel (living or dead) to become Infiltrators or grow into Nestkeepers, can move through vents
* Infiltrators - Disguise as facility personnel to kill others and sabotage equipment
* Nestkeepers - Giant aliens that protect Nests and Nestlings
* Eggs - Hatch into Nestlings given enough time

Space Marines are human soldiers that can appear at some point (when? what conditions?). While they will fight against the Intruders, their real mission is to claim WhiteCliff for the US government and use the alien invasion as a cover up. To that end they will also kill WhiteCliff personnel and take control of key systems and equipment. They do not have full knowledge of Whitecliff's layout, which will slow down their scouting efforts if doors are properly locked. If they reach the Master AI core, the player loses. They are a comparatively small but powerful force, and knowing how to use them effectively to cause the least amount of damage will be another challenge for the player to overcome.

Functions of each type of Space Marine-
* Scouts - Armed with Stun Pistols, will explore the facility to create a map for the rest of the Marines.
* Infantry - Armed with SMG's, will protect areas in their control and assault areas of resistance. Will breach locked doors that have areas they have mapped behind them
* Heavy - Armed with massive laser guns, will make short work of Nestkeepers and drain facility energy recharging, slow to move.

WhiteCliff is the British corporation contracted to run the lunar colony, as well as the name of the colony itself. Its groundbreaking work on self-sufficient systems and its ethical flexibility have made it a hotbed of espionage by corporate rivals, special interest groups, and governments around the world. To combat this, it closely monitors every aspect of life in the colony. This paranoia and Orwellian power structure is the explanation for why they don't call the Military immediately on discovering Extraterrestrial life tearing through their staff and their very expensive facility.

### 1.1 World Definition
List of rooms (or places) in the moon base:
* Entrance lobby/Marine FOB
* Mine (1 or many)
* Spaceship launch pad (1)
* Research Lab (1)
* Factory (for manufacturing items) (1 or many)
* Med bay (1)
* Hydroponics bay (many)
* (optional) Reactor for power (1 or many)

The facility has cameras at fixed points which can be working on broken, and display an arc of view to the player.

## 2.	Story 
The game takes place over the course of 1 Lunar Day (roughly 28 Earth days).  The main story elements are the complications with rocket and the complications with the intruders, that follow separate story threads that meet up at least once in the middle, but otherwise progress independently of each other.



### 2.1.	Theme
“Resonant themes elevate your work from craft to art. An artist is someone who takes you where you could never go alone, and theme is the vehicle for getting there.”

This is important for when other people read your design. Overall, the theme speaks about what kind of story you want to tell: is it comedy, is it serious or is it just fantasyyy...  

For example:
This is a game about sadness and hardships. There are action and happy moments but between each chapter story must progress in a way that clearly state that the Gnumies are sad because they lost their home. It must also have a sense of humor and be funny looking.
You can skip this section if you think it’s irrelevant for your game.

(Theme needed.  Hard to have space corporations without corporate greed, I guess?)

## 3.	Story Progression

The daily status report informs The Master AI (player) that the rocket that is expected to be operational in 1 Lunar Day is almost ready for launch.  The player is introduced to the Task List (optional tutorial) and delivers a part to the spaceship.

On delivery, it is determined that a part breaks and needs to be repaired, materials need to be mined (introduction to miners) before the parts can be synthesized (introduction to service teams).

During mining, mysterious glowing rock is found, take it to holding area.

Story diverges into 2 concurrent threads.

### Intruder thread:


### Science thread:



## 4.	Gameplay

### 4.1.	Goals

In short, why is the player playing your game? It’s good to add this to a separate section so you don’t have to guess while reading through the whole GDD.
For example:
Overall (long term): Build rocket
Gameplay (short term): Manage station, keep everyone alive
### 4.2.	User Skills

This is not the most intuitive section, but it really helps to narrow down your scope if you think about what are the skills your player needs to master in order to play your game. Believe us, writing this list will help you find problems in your Game Design, for example, you may be trying to develop a game for kids but realize you require them to do something that is too advanced for their age, or some inputs may be good for Mobile but not for a Console with a Joystick. Also, if your game is going to have Custom HW built around it, then this list will allow you to figure out what components you’ll need to make it work.

For example:

1. Drag and drop
2. Tap on the screen
3. Memory
4. Puzzle solving
5. Rearranging pieces
6. Manage resources
7. Strategy


### 4.3.	Game Mechanics

This is where you describe your proper game mechanics. Spare no words, when you circulate this GDD around your team, there has to be the least reasonable amount of doubt about what the gameplay should be like. This is a very good section to add some Artwork or Screenshots of your prototype (we prefer to prototype the mechanics and figure out if they are fun before committing resources to a game).

There are complete books and sites with materials about how to describe game mechanics, so we’ll not elaborate with examples here.



### 4.4.	Items and power-ups

We use this section to elaborate on the Game Mechanics. In order to avoid having a single section with everything in our brains poured into it, we use the section above to describe the core mechanics, and this section to talk about things that can be added to the game in order to improve the fun and empower the player.
So, if your game is a match-3 game, then in the previous section you’d go and describe exactly how a match-3 game would work (and adding your variations to the formulae).
In this section you’d add every power up and item the player can use/encounter/buy and how they would affect the core gameplay.
For example:
When finishing a world, you could get a power up related to that world. For example, finishing the volcano world, can give you an item that makes red Gnumies more powerful. It could be a scarf, or something they can wear, and those items could be seen in-game later. You can level up items using in-game currency, or use real money to acquire in-game currency packs…. 

### 4.5.	Progression and challenge

This is also a very subjective section that may or may not work in your design. Our idea behind this section is to elaborate on how the difficulty will increase throughout the game, and making sure we give the player the tools to catch up with it.

For example:

Difficulty will advance by making the enemies harder. To mitigate difficulty, the user will have to play better, level up Gnumies and use items (also level up the items).
Also, here we can talk about the way players will unlock new levels or missions.
For example:
Each boss drops a key with a jewel of that world’s color. Worlds can be tackled in any order. When the user beats every world and has every key, then he can go and work his way through the last world. The order in which a user tackles each world can be chosen by him. The boss at the end of a world drops a key that can be used to open a different world. Once the item is used, it is lost forever. That way, the user must complete the world he selected before opening the next. At that point the difficulty for that world is set


### 4.6.	Losing

Yes, losing! What are the losing conditions? Time, health, all of them? This is the section where you describe how the player gets to see your Game Over screen.
For example:
These are the losing conditions: losing by running out of time, losing by running out of moves, losing when there are no available combinations. 
When the player loses, there must be an image showing the Gnumies wounded/scratched. Maybe they can lose some hair and you can see the skin under the hair. 

## 5. Art style

This section is self-explanatory, here’s where you describe your ideas about what the game should look like. Since a picture is worth a thousand words, this is a great place to add some concept art.

For example:

This is a 2D isometric game, with high quality 2D sprites. The character design should resemble that of Studio Ghibli. 

Everything should be very colorful and feel alive, with highly animated scenarios and layered backgrounds….



## 6. Music and Sounds

“Music is the language of the soul, and as such, it speaks to players on a deep level.” – Jesse Schell, Book of Lenses
Here is where you describe your Music and Sound FX. Depending on how important this is in your game, then you can split the section in different sub-sections.

For example:

The music should have a Retro style, appealing to 8 bit nostalgia but high quality. 
It’s important that a lot of sound effects praise the user when he does something good. There should be immediate and positive feedback. 
When time is running low, add a sound that makes the user nervous. 
The sad scenes should be accompanied by Accordion/Violin music and sound like a sorrowful Tango.
For In-Game music, use a more relaxed approach with happy tunes and going up on tempo as the level progresses. When in caves the music should sound muffled.


## 7. 	Technical description

Here’s where you describe the platforms you’d be launching for and tools you’ll be using or are considering to use throughout your development. This should not be a detailed technical description, for that you have the Technical Design Document (TDD). Here we are just scratching the Surface.

Example:

Initially, the game will be Mobile Cross-platform:

iOS
Android
Windows Phone

Follow with PC standalone version and Facebook Canvas.

Could add Mac and/or console support (through e-stores) in a future.

Consider the following engines: Marmalade, Unity 3D, Unreal Engine 4.

For project management use JIRA. Use Perforce for storing code and assets.

TBD properly in Technical Design Document.


## 8. Marketing & Funding
A completely optional section, but write your ideas now so you don’t forget them later. It’s important to think about how you are going to market your game even before starting your development. It’s also important to know where the money to make the game is coming from.
“A plan is a real thing.” – Jesse Schell, Book of Lenses
For example:
Prototype the first level, and launch a Kickstarter campaign where we show that level.
Try to land a publishing deal. 
Is there any Government funding we can apply to?
Create a press kit and send to gaming news websites.
Start a YouTube Channel and post development diary videos.
Etc.…
### 8.1.	Demographics
It’s important to know who you’ll be targeting, this should spill into the game design. If you are targeting 15 to 25 year old males, then your main character probably shouldn’t be a pink pony (no that there’s anything wrong with it).

Example: 

Age: 12 to 50 
Sex: Everyone
Casual players mostly

### 8.2.	Platforms & Monetization
You can detail a little bit more how you are going to approach release on each platform.

For example:

Initially: Free android app with in-game ads, and paid version without ads. 

Free iOS with ads. Paid iOS version without ads.

In game purchases.

Consider: Windows 8, Windows Phone 8, XBOX live and Nintendo e-shop.

### 8.3.	Localization
Your supported languages. Just add whatever you have in mind, this is something that probably won’t be a priority.
Example:
Initially English/Spanish. Later update with: Italian, French, German, etc.
Consider getting an Asian publisher for expanding to Asia, someone that can help with localization.

## 9. Other ideas
Another completely optional section. If you have ideas that you are not sure if they should go in the game or not, just add them here so you don’t forget them.
For example:
Level designer
Be able to rate levels created by other users
Achievements
Leaderboards
Should the game have a Multiplayer mode? 
“Generally, it is safe to assume that a multiplayer online game will take four times the effort and expense to create compared to a similar single-player game.” 
“There is an old rule of thumb that it takes six months to balance your game after you have a completely working version” – Jesse Schell, Book of Lenses
