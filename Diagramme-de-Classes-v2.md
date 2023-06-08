[-> Home](Home)
```plantuml
@startuml

abstract Entity
{
# itsRect : QRect
# itsSprite : QPixmap *
# itsX: short 
# itsY: short 
+ Entity(short x, short y, short height, short width, QPixmap *sprite)
+ getItsX() : short
+ getItsY() : short
+ getItsHeight() : short
+ getItsWidth() : short
+ display(QPainter * painter) : void
+ getItsRect() : QRect *
+ setX( short newX) : void
+ setY( short newY) : void
+ moveTo() : void
}

class Spawner
{
+ Spawner( short x,  short y,  short height,  short width, QPixmap * sprite)
+ appears(Enemy * enemy) : void
}

class Despawner
{
+ Despawner( short x,  short y,  short height,  short width, QPixmap * sprite)
+ disappears(Enemy * enemy) : void
}

enum HMISTATE
{
MAINMENU
PAUSEMENU
GAMEOVER
GAME
}

class Block
{
- itsState : bool
- itsCounter : unsigned short
+ Block( short x,  short y,  short height,  short width, QPixmap * sprite)
+ getItsState() : bool
+ setItsState(newItsState : bool) : void
+ increment() : void
+ getItsCounter() : unsigned short
}

class Player
{
- itsLivesNb : short
- itsSpeedX : short
- itsSpeedY : short
- isOnTheGround : bool
- itsMaxSpeedX : short
- itsMaxSpeedY : short
- itsState : bool
+ Player( short x,  short y,  short height,  short width, QPixmap * sprite)
+ getItsState() : bool
+ move() : void
+ setItsXSpeed(newItsXSpeed : short) : void
+ setItsYSpeed(newItsYSpeed : short) : void
+ setItsLivesNb(newItsLivesNb : short) : void
+ getItsLivesNb() : short
+ getItsXSpeed() : short
+ getItsYSpeed() : short
+ setIsOnTheGround(newIsOnTheGround : bool) : void
+ getIsOnTheGround() : bool
}

class Money
{
- itsType : MONEYTYPE
+ getItsType() : MONEYTYPE
}

enum moneyType
{
RED = 100
YELLOW = 250
BILL = 500
}

class Enemy
{
# itsSpeedX : short
# itsSpeedY : short
# itsState : short
# itsType : EnemyType
# isOnTheGround : bool
+ Enemy( short height,  short width, QPixmap * sprite)
+ getItsXSpeed() : short
+ getItsYSpeed() : short
+ getItsState() : bool
+ getItsType() : EnumType
+ setItsXSpeed(newItsXSpeed : short) : void
+ setItsYSpeed(newItsYSpeed : short) : void
+ setItsState(newItsState : bool) : void
+ setIsOnTheGround(newIsOnTheGround : bool) : void
+ getIsOnTheGround() : bool
+ move() : void
}

enum EnemyType
{
STANDARD = 100
FREEZER = 200
GIANT = 300
JUMPER = 400
ACCELERATOR = 500
}

class Standard
{
+ Standard( short height,  short width, QPixmap * sprite)
}

class Jumper
{
+ Jumper( short height,  short width, QPixmap * sprite)
+ move() : void
}

class HMI
{
- state : MenuState
- stackedWidget : QStackedWidget *
- mainMenuWidget : QWidget *
- pauseMenuWidget : QWidget *
- gameMenuWidget : QWidget *
- gameOverMenuWidget : QWidget *
- keyPressEvent(QKeyEvent* event) : void
- keyReleaseEvent(QKeyEvent* event) : void
- mainLayout : QVBoxLayout *
- pauseLayout : QVBoxLayout *
- gameOverLayout : QVBoxLayout *
- gameLayout : QVBoxLayout *
- rulesLayout : QVBoxLayout *
- rulesText : QLabel *
- scoresLabel : QLabel *
- scoresLabelGameOver : QLabel *
- startGameButton : QPushButton *
- rulesButton : QPushButton *
- quitGameButton : QPushButton *
- resumeButton : QPushButton *
- quitToMainButton : QPushButton *
- quitToMainButton2 : QPushButton *
- goBackButton : QPushButton *
- itsLevel : Level *
- itsPlayer : Player *
- itsGame : Game *
- itsTimer : QTimer *
- paintEvent(QPaintEvent* event) : void
+ HMI(Level *itsLevel, Player *itsPlayer, Game * game, QWidget *parent = nullptr)
+ <<virtual>> ~HMI()
+ displayMainMenu(std::vector <std::pair <std::string , unsigned int >> highscores) : void
+ displayPauseMenu() : void
+ displayGameOverMenu(std::vector <std::pair <std::string , unsigned int >> highscores) : void
+ displayGame() : void
+ startGame() : void
+ displayRules() : void
+ close() : void
+ resume() : void
+ leave() : void
+ refreshAll() : void
+ gameLoop() : void
}

class Accelerator
{
+ Accelerator( short height,  short width, QPixmap * sprite)
+ move() : void
}

enum Sides
{
LEFT = 0
RIGHT = 1
}

class Level
{
- itsId : unsigned short
- itsMinDelay : unsigned short
- itsMaxDelay : unsigned short
- itsLevelFile : string
- itsBlockList : vector<Block *>
- itsEnemiesList : vector<Enemy *>
- itsRemainingEnemies : vector<Enemy *>
- itsSpawnerList : vector<Spawner *>
- itsDespawnerList : vector<Despawner *>
- itsEnemyAppearsTimes : vector<short : unsigned>
- itsEnemyAppearsSides : vector<Sides>
- active : bool
+ Level(std::string levelFilePath, TileSet * tileSet)
+ getItsBlockList() : vector<Block *>
+ getItsEnemiesList() : vector<Enemy *>
+ getItsSpawnerList(): vector<Spawner *>
+ getItsDespawnerList() : vector<Despawner *>
+ display(painter : QPainter *) : void
+ removeEnemy(enemy : Enemy *) : void
+ getItsId() : unsigned short
+ getItsMinDelay() : unsigned short
+ getItsMaxDelay() : unsigned short
+ getItsEnemyAppearsTimes() : vector<unsigned short>
+ getItsEnemyAppearsSides() : vector<Sides>
+ getItsRemainingEnemies() : vector<Enemy *>
+ appears(enemy : Enemy *)
+ activate() : void
+ isActive() : bool
}

class DB_Score
{
+ loadScores(): vector<pair<string , uint>*>*
+ saveScore(theName : string, theScore unsigned int): void
}

class Game
{
- itsTileSet : TileSet *
- itsPlayer : Player *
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
- itsPlayerTile : QPixmap*
- itsBlockTilesList[2] : QPixmap*
- itsGroundTile : QPixmap*
- itsEnemyTilesList[2] : QPixmap*
- itsSpawnerTilesList[2] : QPixmap*
- itsDespawnerTilesList[2] : QPixmap*
+ TileSet(std::string aFilePath) : QPixmap*
+ getItsPlayerTile() : QPixmap*
+ getItsBlockTile() : QPixmap*
+ getItsBlockHitTile() : QPixmap*
+ getItsGroundTile() : QPixmap*
+ getItsEnemyTile() : QPixmap*
+ getItsEnemyHitTile() : QPixmap*
+ getItsSpawnerTile(index : unsigned short) : QPixmap*
+ getItsDespawnerTile(index : unsigned short) : QPixmap*
}

class Giant
{
+ Giant ( short height,  short width, QPixmap * sprite)
}

class Freezer extends Enemy
{
+ Freezer ( short height,  short width, QPixmap * sprite)
+ move() : void
}

@enduml
```