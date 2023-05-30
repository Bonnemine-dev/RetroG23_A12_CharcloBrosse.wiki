```plantuml
@startuml

abstract Entity{
{field} 
# itsPosX : unsigned short 
# itsPosY : unsigned short 
# itsHeight : unsigned short 
# itsWidth : unsigned short 
# itsSprite : Sprite
{method}
}

class Sprite{
{field} 
- itsPosX : unsigned short 
- itsPosY : unsigned short 
- itsHeight : unsigned short 
- itsWidth : unsigned short
- itsImage : QImage
{method}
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

class block{
{field}
- itsState : bool
{method}
}

class Player{
{field}
- itsSpeedX : short
- itsSpeedY : short
- itsState : bool
{method}
}

class Money{
{field}
- itsType : moneyType
{method}
}

enum moneyType{
RED = 100
YELLOW = 250
BILL = 500
}

class Enemy{
{protected}
# itsSpeedX : short
# itsSpeedY : short
# itsState : short
# {static} itsType : enemyType
{method}
+ <<static>> move() = 0 : void
}

enum enemyType{
STANDARD
FREEZER
GIANT
JUMPER
ACCELERATOR
}

class Standard{
{field}
- itsSpeed
- itsState
{method}
+ move() : void
+ setItsSpeed(theNewSpeed : short) : void
}

class Jumper{
{field}
- itsNbBlockRange : unsigned short
{method}
}

class accelerator{
{field}
- itsAccelerationStage : unsigned short  
{method}
}

class DB_score{
}

class level{
{field}
-itsLevelFilePath : string
{method}
}

class Game{
{field}
- itsTileset : TileSet
- itsScore : unsigned int 
- itsLevel : unsigned short
- itsEntityList : vector<Entity*>
- itsDBScore : DB_Score
{method}
}

class tileSet{
{field}
- itsSpriteList : vector<Sprite*>
{method}
}
@enduml
```