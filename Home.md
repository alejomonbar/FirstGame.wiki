Game Design

Objective

Collect all the coins in the level and get to the goal. Levels should feature a single puzzle and focus on the characteristics of three characters. These characters have certain skills like can fly, heavy or jump.

Gameplay Mechanics

The game uses normal platformer physics. A player can move, jump and climb. the player can lost the game if don't follow the correct order. The world contains the player, platforms, and objects (e.g. button, doors...).

The player can change the character. In early levels the characters only have some skills. In later levels the game will introduce more skills. An example of this would be a the possibility of dig. 

Level Design

Levels should be focused around a single puzzle consist in  touch some point with a character in the level, combines the skills of each character.

Since the controls rely on swipes and not a joystick like normal platformers, levels should be laid out horizontally. Levels should not force a player to backtrack. It is best to design levels so the player can flow through them without having to repeatedly stop.

Technical

Scenes

Main Menu (needs continue button to avoid level select when possible)
Level Select
Gameplay

Swipe based controls
Swipe left/right to move left/right -> left side
Swipe up/ down to jump/ apply the ability  -> right side
When near ladder, swipe up/down to climb
Tap and hold to rewind time
Classes/CCBs

Scenes
Main Menu
Level Select
Gameplay
Nodes/Sprites
Entity (abstract superclass)
Player
Enemy
WorldObject (abstract superclass)
Bacon
Keys
Gates
MVP Milestones

Week 1 (7/7 - 7/11/2014)

Implement platformer physics
Add gravity to all entities/objects
Entity movement
Jump
Climbing
Resolve player/enemy death
Control scheme for player
Week 2 (7/14 - 7/18/2014) - finishing a playable build

Implement keys and gates
Rewind implementation -- get started on this ASAP!!
Start implementing objects immune to rewind
Week 3 (7/21 - 7/25/2014)

Finish and polish rewind implementation
Level design -- playtest often!!
Save user data -- how many bacon collected in each level
Week 4 (7/28 - 8/1/2014) - finishing core gameplay

Refine levels -- playtest even more often!!
Refine control scheme
Week 5 (8/4 - 8/8/2014)

Level select scene
Determine what other polish is needed
Week 6 (8/11 - 8/15/2014) - finishing the polish

Work on rewinding particle effects
Integrate analytics
Screenshots
Write game description for App store
Play around with Apportable to see if Android release is feasible