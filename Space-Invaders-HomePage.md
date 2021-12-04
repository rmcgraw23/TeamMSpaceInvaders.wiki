Welcome to the TeamMSpaceInvaders wiki!

Overview: This Space Invaders project provides a small arcade game which allows the player to control a player ship which they can move and shoot with. The player can play through different levels with increasing difficulty and gain power ups along the way. There are three levels with increasing difficulty and a bomb power up that the player can gain which gives seven bombs which can take out two ships each.

Contributions:

Ryan McGraw - 
- Factored out a bullet manager and refactored the timers down into one.
- implemented the High score board which the player can:
  - sort by name first 
  - sort by level first 
  - sort score first (natural sort)
  - Add their name to the boar if their score is in the top ten.
- Implemented the bonus ship into the game which the player can destroy for bonus point and a power up.
- Implemented the power up which gives the players seven bombs for each bonus ship destroyed.


Kenneth Mitchell - 
- Refactored out a PlayerShipManager & EnemyShipManager.
- Added a static Collision Detector class to check for collision between GameObjects.
- Added sound effects.
- Created an EnemyShip factory.
- Added functionality for the player to shoot while moving.
- Added 3 levels to the game.
- Updated the Canvas size.
- Created the BonusShip sprite.
- Updated the enemy ship movement patterns for levels 2 & 3.
- Added a start screen to the game.
- Added shields to the game.
- Added functionality for the Level 4 & Bonus ships to be able to shoot at the player.
- Wow factor.

Wow Factor: 
- Added functionality for the player ship to be able to move half way up the game board and back down. 