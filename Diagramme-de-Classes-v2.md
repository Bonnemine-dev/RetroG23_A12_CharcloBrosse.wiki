[-> Home](Home)
```plantuml
@startuml

abstract Entity
{
# itsPosX : unsigned short 
# itsPosY : unsigned short 
# itsHeight : unsigned short 
# itsWidth : unsigned short 
# itsSprite : Sprite
+ getItsPosX() : unsigned short
+ getItsPosY() : unsigned short
+ getItsHeight() : unsigned short
+ getItsWidth() : unsigned short
}

class Sprite
{
- itsPosX : unsigned short 
- itsPosY : unsigned short 
- itsHeight : unsigned short 
- itsWidth : unsigned short
- itsImage : QImage
+ display() : void
+ moveTo(newItsPosX : unsigned short, newItsPosX : unsigned short) : void
}

class Spawner
{
- itsSpawnPosX : unsigned short 
- itsSpawnPosY : unsigned short 
- itsDispawnPosY : unsigned short 
- itsDispawnPosY : unsigned short 
- itsSpawnSprite : Sprite
- itsDispawnSprite : Sprite
}

enum HMISTATE
{
MAINMENU
PAUSEMENU
GAMEOVER
GAME
}

class block
{
- itsState : bool
- itsCounter : unsigned short
+ getItsState() : bool
+ setItsState(newItsState : bool) : void
+ incrementCounter() : void
}

class Player
{
- itsNumberBrush : unsigned short
- itsSpeedX : short
- itsSpeedY : short
- itsMaxSpeedX : short
- itsMaxSpeedY : short
- itsState : bool
+ getItsState() : bool
+ move() : void
+ setItsXSpeed() : void
+ setItsYSpeed() : void
}

class Money
{
- itsType : MONEYTYPE
+ getItsType() : MONEYTYPE
}

enum moneyType{
RED = 100
YELLOW = 250
BILL = 500
}

class Enemy
{
# itsSpeedX : short
# itsSpeedY : short
# itsState : short
# {static} itsType : enemyType
+ <<virtual>> move() = 0 : void
}

enum ENEMYTYPE
{
STANDARD
FREEZER
GIANT
JUMPER
ACCELERATOR
}

class Standard extends Enemy
{
- itsSpeed : short
- itsState : bool
+ move() : void
+ setItsSpeed(theNewSpeed : short) : void
}

class Jumper extends Enemy
{
- itsNbBlockRange : unsigned short
}

class HMI
{
- itsState : HMIState
+ displayMainMenu(HighScores) : void
+ displayPauseMenu() : void
+ displayGameOverMenu(Highscores) : void
+ refreshAll() : void
}

class Accelerator extends Enemy
{
- itsAccelerationStage : unsigned short  
}

class Level
{
- itsLevelFile
- itsBlocks() : vector<Entity*>*
- itsEnemies() : vector<Entity*>*
- itsPlayers() : vector<Entity*>*
- itsObstacles() : vector<Entity*>*
- itsMoney() : vector<Entity*>*
- itsSpawners() : vector<Spawner*>
+ display() : void
???+ allgetterremoveEnemy(Enemy *) : void???
+ removeMoney(Money*) : void
}

class DB_Score
{
+ loadScores(): vector<pair<string , uint>*>*
+ saveScore(theName : string, theScore unsigned int): void
}

class Game
{
- itsTileSet : TileSet
- itsScore : unsigned int 
- itsLevel : unsigned short
- itsEntityList : vector<Entity*>
- itsDBScore : DB_Score
+ isCollision(theFirstEntity Entity*, theSecondEntity Entity*) : bool
+ isCollision(theFirstEntity Entity*, theSpawner Spawner*) : bool
+ gameLoop() : void
+ checkAllCollision() : void
+ isPlayerToEnemyCollision() : bool
+ isLevelFinished() : bool
+ moveAll() : void
}

class tileSet
{
- itsSpriteList : vector<Sprite*>
}

class Giant extends Enemy
{
}

class Freezer extends Enemy
{
}

@enduml
```