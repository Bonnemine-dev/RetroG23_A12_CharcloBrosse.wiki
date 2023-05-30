class Trainer{
{field} 

{method}

}

```plantuml
@startuml

abstract Entity{
{field} 
# itsPosX : unsigned short int 
# itsPosY : unsigned short int 
# itsHeight : unsigned short int 
# itsWidth : unsigned short int 
# itsSprite : Sprite
{method}
}

class Sprite{
{field} 
- itsPosX : unsigned short int 
- itsPosY : unsigned short int 
- itsHeight : unsigned short int 
- itsWidth : unsigned short int
- itsImage : QImage
{method}
}

class Spawner{
{field} 
- itsSpawnPosX : unsigned short int 
- itsSpawnPosY : unsigned short int 
- itsDispawnPosY : unsigned short int 
- itsDispawnPosY : unsigned short int 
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
- itsSpeedX : short int
- itsSpeedY : short int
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
# itsSpeedX : short int
# itsSpeedY : short int
# itsState : short int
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
+ setItsSpeed(theNewSpeed : short int) : void
}

class Jumper{
{field}
- itsNbBlockRange : unsigned short int
{method}
}

class accelerator{
{field}
- itsAccelerationStage : unsigned short int  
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
- itsLevel : unsigned short int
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