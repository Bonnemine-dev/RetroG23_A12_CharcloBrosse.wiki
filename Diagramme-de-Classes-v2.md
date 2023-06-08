[-> Home](Home)
```plantuml
@startuml
skinparam classAttributeIconSize 0
skinparam genericDisplay old
hide empty members

abstract Entity{
{field} 
# itsPosX : unsigned short 
# itsPosY : unsigned short 
# itsHeight : unsigned short 
# itsWidth : unsigned short 
# itsSprite : Sprite
{method}
+ getItsPosX() : unsigned short
+ getItsPosY() : unsigned short
+ getItsHeight() : unsigned short
+ getItsWidth() : unsigned short
}

class Sprite{
{field} 
- itsPosX : unsigned short 
- itsPosY : unsigned short 
- itsHeight : unsigned short 
- itsWidth : unsigned short
- itsImage : QImage
{method}
+ display() : void
+ moveTo(newItsPosX : unsigned short, newItsPosX : unsigned short) : void
}

class Spawner{
{field} 
- itsSpawnPosX : unsigned short 
- itsSpawnPosY : unsigned short 
- itsDispawnPosY : unsigned short 
- itsDispawnPosY : unsigned short 
- itsSpawnSprite : Sprite
- itsDispawnSprite : Sprite
{method}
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
{field}
- itsState : bool
- itsCounter : unsigned short
{method}
+ getItsState() : bool
+ setItsState(newItsState : bool) : void
+ incrementCounter() : void
}

class Player
{
{field}
- itsNumberBrush : unsigned short
- itsSpeedX : short
- itsSpeedY : short
- itsMaxSpeedX : short
- itsMaxSpeedY : short
- itsState : bool
{method}
+ getItsState() : bool
+ move() : void
+ setItsXSpeed() : void
+ setItsYSpeed() : void
}

class Money
{
{field}
- itsType : MONEYTYPE
{method}
+ getItsType() : MONEYTYPE
}

enum moneyType{
RED = 100
YELLOW = 250
BILL = 500
}

class Enemy
{
{field}
# itsSpeedX : short
# itsSpeedY : short
# itsState : short
# {static} itsType : enemyType
{method}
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
{field}
- itsSpeed : short
- itsState : bool
{method}
+ move() : void
+ setItsSpeed(theNewSpeed : short) : void
}

class Jumper extends Enemy
{
{field}
- itsNbBlockRange : unsigned short
{method}
}

class HMI
{
{field}
- itsState : HMIState
{method}
+ displayMainMenu(HighScores) : void
+ displayPauseMenu() : void
+ displayGameOverMenu(Highscores) : void
+ refreshAll() : void
}

class Accelerator extends Enemy
{
{field}
- itsAccelerationStage : unsigned short  
{method}
}

class Level
{
{field}
- itsLevelFile
- itsBlocks() : vector<Entity*>*
- itsEnemies() : vector<Entity*>*
- itsPlayers() : vector<Entity*>*
- itsObstacles() : vector<Entity*>*
- itsMoney() : vector<Entity*>*
- itsSpawners() : vector<Spawner*>
{method}
+ display() : void
???+ allgetterremoveEnemy(Enemy *) : void???
+ removeMoney(Money*) : void
}

class DB_Score
{
{field}
{method}
+ loadScores(): vector<pair<string , uint>*>*
+ saveScore(theName : string, theScore unsigned int): void
}

class Game{
{field}
- itsTileSet : TileSet
- itsScore : unsigned int 
- itsLevel : unsigned short
- itsEntityList : vector<Entity*>
- itsDBScore : DB_Score
{method}
+ isCollision(theFirstEntity Entity*, theSecondEntity Entity*) : bool
+ isCollision(theFirstEntity Entity*, theSpawner Spawner*) : bool
+ gameLoop() : void
+ checkAllCollision() : void
+ isPlayerToEnemyCollision() : bool
+ isLevelFinished() : bool
+ moveAll() : void
}

class tileSet{
{field}
- itsSpriteList : vector<Sprite*>
{method}
}

class Giant extends Enemy{
}

class Freezer extends Enemy{
}
@enduml
```