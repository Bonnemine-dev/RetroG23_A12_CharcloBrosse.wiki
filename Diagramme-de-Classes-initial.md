[-> Home](Home)
```mermaid
classDiagram
	class Sprite{
		- itsImage : QPixMap
		- itsX : unsigned short
		- itsY : unsigned short*
		- itsWidth : usigned short
		- itsHeight : unsigned short
		+ display() : void
		+ moveTo(x : unsigned short, y : unsigned short)
	}
	class Entity{
	<<abstract>>
		# itsX : ushort
        # itsY : ushort
        # itsHeight : ushort
        # itsWidth : ushort
        + getItsPosX()
        + getItsPosY()
        + getItsHeight()
        + getItsWidth()
    }
    class Player{
        - itsLivesNb : ushort
        - itsXSpeed : short
        - itsYSpeed : short
        - itsMaxXSpeed : short
        - itsMaxYSpeed : short
        - itsState : bool
        + getItsState() : bool
        + move() : void
        + setItsXSpeed() : void
        + setItsYSpeed() : void
    }
    class Obstacle
    class Money{
        + getItsType()
    }
    class Bloc{
        - itsState : bool
        - itsCounter : ushort
        + getItsState() : bool
        + setItsState(bool newState) : void
        + increment() : void
    }
    class SpawnerDespawner{
        - itsSpawnX : ushort
        - itsSpawnY : ushort
        - itsDespawnX : ushort
        - itsDespawnY : ushort
        + display : void()
    }
    class Enemy{
        <<abstract>>
        # itsXSpeed: short
        # itsYSpeed: short
        # itsState: bool
        # itsType : EnemyType
        + <<virtual>> move() : void
        + setItsXSpeed() : void
        + setItsYSpeed() : void
        + <<virtual>> setItsState() : void
    }
    class Standard
    class Freezer
    class Giant
    class Jumper{
        - itsNbBlockRan : unsigned short
        + move() : void
    }
    class Accelerator{
        -itsAccelState :ushort
        + setItsState: void
        + move() : void
    }
    class Level{
        - itsLevelFile : string
        - itsBlockList : vector<Entity*>
        - itsEnemyList : vector<Entity*>
        - itsObstacleList : vector<Entity*>
        - itsMoneyList : vector<Entity*>
        - itsSpawnerDispawnerList : vector<SpawDIsp*>
        + getItsBlockList() : vector<Entity*>
        + getItsEnemyList() : vector<Entity*>
        + getItsPlayerList() : vector<Entity*>
        + getItsObstacleList() : vector<Entity*>
        + getItsMoneyList() : vector<Entity*>
        + getItsSpawnerDispawnerList() : vector<SpawDIsp*>
        + removeEnemy(Enemy *) : void
        + removeMoney(Money *) : void
        + display() : void
    }
    class HMI{
        + displayMainMenu(HighScores) : void
        + displayPauseMenu() : void
        + displayGameOverMenu(Highscores) : void
        + refreshAll() : void
        + startGame() : void
        + displayRules() : void
        + close() : void
    }
    class DB_Score{
        - itsFilePath : string
        + loadScores(): vector <pair <string , uint >>
        + saveScore(string name, int score): void
    }
    class TileSet{
        - itslFilePath : string
        - itsPlayerTilesList : QPixMap[]
        - itsEnemyTilesList : QPixMap[]
        - itsObstacleTilesList : QPixMap[]
        - itsSpawnDespTilesList :QPixMap[]
        - itsMoneyTilesList : QPixMap[]
        - itsBlocTilesList :QPixMap[]
        + getPlayerTile(index) : QPixMap
        + getEnemyTile(index) : QPixMap
        + getObstacleTile(index) : QPixMap
        + getSpawnDespTile(index) : QPixMap
        + getMoneyTile(index) : QPixMap
        + getBlocTile(index) : QPixMap
    }
    class Game{
        - itsScore : uint
        - checkCollid(Entity* entityA, Entity* entityB) : bool
        - checkCollid(Entity* entityA, Spawner/Despawner*  point) : bool
        + gameLoop() : void
        - checkAllCollid() : void
        - checkPlayerToEnemyCollid() : void
        - checkPlayerToPlayerCollid() : void
        - checkEnemyToEnemyCollid() : void
        - checkEnemyToBlocCollid() : void
        - checkPlayerToBlocCollid() : void
        - checkEnemyToSpawnerCollid() : void
        - checkPlayerToMoneyCollid() : void
        - isLevelFinished() : void
        - moveAll() : void
    }
    class MoneyType{
        <<enumeration>>
        RED = 100
        YELLOW = 250
        BILL = 500
    }
    class EnemyType{
        <<enumeration>>
        Standard
        Freezer
        Giant
        Jumper
        Accelerator
    }
    class HMIState{
    <<enumeration>>
	    MAINMENU
		PAUSEMENU
		GAMEOVER
		GAME
    }

    Game --* SpawnerDespawner : - itsSpawnerDespawner[2]
    Game --* Level : - itsLevel *
    Game --* HMI : - itsHMI *
    Game --* DB_Score : - itsDB_Score *
    Game --* TileSet : - itsTileSet *
    Game --> Player
    Game --> Money
    Game --> Standard
    Game --> Freezer
    Game --> Giant
    Game --> Jumper
    Game --> Accelerator
    Game --> Entity
    Enemy --* EnemyType : - itsType
    Money --* MoneyType : - itsType
    HMI --* HMIState : - itsState
    Entity --* Sprite : - itsSprite *
    SpawnerDespawner --* Sprite : - itsSpawnerSprite
    SpawnerDespawner --* Sprite : - itsDespawnerSprite
    Standard --|> Enemy
    Freezer --|> Enemy
    Giant --|> Enemy
    Jumper --|> Enemy
    Accelerator --|> Enemy 
    Enemy --|> Entity
    Player --|> Entity
    Obstacle --|> Entity
    Bloc --|> Entity
    Money --|> Entity
    Level --* Enemy
    Level --* Standard
    Level --* Freezer
    Level --* Giant 
    Level --* Jumper
    Level --* Accelerator
    Level --* Money 
    Level --* Bloc
    Level --* Obstacle
    Level --* SpawnerDespawner
    TileSet --> Sprite
    HMI --> Entity
```
___
# Définitions des classes :
## Entity Class

## Sprite Class
### +display()
Affiche le l'image aux coordonnées actuelles
### +moveTo(x, y)
Change les coordonnées x et y

## Bloc Class
### +increment()
Incrémente le compteur itsCounter jusqu'à la valeur max définit puis setItsState(false) et réinitialise le itsCounter

## Jumper Class
### +move()
Avance et saute tout les 3 blocs de 3 blocs avec un itsNbBloc qui se réinitialise quand il touche le sol

## Accelerator Class
### +move()
Incrémente la position par sa vitesse multipliée par son état et setItsXSpeed()

## TileSet Class
### +TileSet()
Récupère les images du TileSet et vient les ranger dans les listes correspondantes

## DB_Score Class
### +loadScore()
Vient chercher les scores dans le fichier hightScore et retourne un vecteur qui les contient

## Level Class
### +Level()
Lis dans le json, crée les entités nécessires et les ajoute dans les vecteurs correspondants
### +removeEnemy(Enemy *) / +removeMoney(Money *)
Supprime l'Enemy * du vecteur d'Enemy du Level (pareil pour Money *)

## HMI Class
### +refreshAll()
Appel toutes les méthodes display() des Entity

## HMI Class
### +refreshAll()

## Game Class
### +moveAll()
Appel toutes les méthodes move()

oklm