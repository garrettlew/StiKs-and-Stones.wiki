## Game Design
**StiK Balance**

### Objective
>Balance a stick for as long as you can by tapping. The game should be fun for short cycles but also hard and frustrating. 

### Gameplay Mechanics

>The game uses simple physics. The game is single player. The Stick can tilt left or right until it falls off the hand holding it. The Stick should not be able to be balanced infinitely. The game contains a Stick and a hand holding it. Score will be tracked by how long the Stick is balanced before it falls. Later one may be able to share their score. Also there will be stones flying at the pencil that you will have to destroy.

**Core Loop:**

	Start Game -> balance Stick -> Stick falls -> play again

### Level Design

>Only one Game Play Scene. There will be a simple easy color background, an open upward facing hand and a Stick balancing on tip on the hand. The scene will be vertical because everything is tall and not wide. 

## Technical
### Scenes
* Game Play

### Controls/Input
* tapping based controls
 * Tap Left side to add right tilt to Stick 
 * Tap Right side to add left tilt to Stick

### Classes/CCBs
* Scenes
 * Game Play
* Nodes/Sprites
 * Stick
 * Animations?
  * Blowing animation to tilt Stick
  * Engraving High Score on Stick

## MVP Milestones
### Week 1 (7/6 - 7/10/2015)
* Implement a Stick that is affected by physics
 * A Hand that the Stick balances on
 * Stick should automatically start to lean/fall because it’s impossible to balance a Stick forever
 * Stick tilt should accelerate as it falls more

### Week 2 (7/13 - 7/17/2015) - finishing a playable build
* Implement tapping that tilts Stick left or right
* Restart button/ Restarts automatically and there is an animation that shows it’s starting again when one taps
* Implement the scoring system
* Implement Stone projectiles
	
### Week 3 (7/20 - 7/24/2015)
* Polish
 * Get sprites and Animations
* Play Test and Save User Data
 * Refine Game so not to easy/boring but also not to hard/frustrating

### Week 4 (7/27 - 7/31/2015) - finishing core gameplay
* Refine Sprites and Animations
* Refine Game if not fun
 * add stuff to make it more challenging
  * objects that fly to knock Stick unless you tap them
  * hand may shake
 * or make it easier
* Sharing Score

### Week 5 (8/3 - 8/7/2015)- finishing the polish
* Refine
* Ship

### Week 6 (8/10 - 8/14/2015)
* Analyze Reviews and Feedback
* Refine based on feedback