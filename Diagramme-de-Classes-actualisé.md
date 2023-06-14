[-> Home](Home)
```plantuml
@startuml

abstract Entity
{
# itsRect : QRect
# itsSprite : QPixmap *
# itsX: short 
# itsY: short 
+ Entity(x : short, y : short, height : short, width : short, sprite : QPixmap *)
+ getItsX() : short
+ getItsY() : short
+ getItsHeight() : short
+ getItsWidth() : short
+ display(painter : QPainter *) : void
+ getItsRect() : QRect *
+ setX( short newX) : void)
+ setY( short newY) : void)
+ moveTo() : void
}

class Spawner
{
+ Spawner(x : short, y : short, height : short, width : short, sprite : QPixmap *)
+ appears(enemy : Enemy *) : void
}

class Despawner
{
+ Despawner(x : short, y : short, height : short, width : short, sprite : QPixmap *)
+ disappears(enemy : Enemy *) : void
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
+ Block(x : short, y : short, height : short , width : short , sprite : QPixmap *)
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
+ Player(x : short, y : short , height : short, width : short , sprite : QPixmap *)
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
- itsType : MoneyType
+ getItsType() : MoneyType
}

enum MoneyType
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
+ Enemy(height : short, width : short , sprite : QPixmap *)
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
+ Standard(height : short, width : short , sprite : QPixmap *)
}

class Jumper
{
+ Jumper(height : short, width : short, sprite : QPixmap *)
+ move() : void
}

class HMI {
    - DBSCORE: DB_Score *
    - state: MenuState
    - stackedWidget: QStackedWidget *
    - mainMenuWidget: QWidget *
    - pauseMenuWidget: QWidget *
    - gameMenuWidget: QWidget *
    - gameOverMenuWidget: QWidget *
    - rulesMenuWidget: QWidget *
    - gameOverTop10MenuWidget: QWidget *
    - mainLayout: QVBoxLayout *
    - middleLayout: QHBoxLayout *
    - leftLayout: QVBoxLayout *
    - rightLayout: QVBoxLayout *
    - pauseLayout: QVBoxLayout *
    - gameOverLayout: QVBoxLayout *
    - gameLayout: QVBoxLayout *
    - rulesLayout: QVBoxLayout *
    - levelLayout: QVBoxLayout *
    - gameTitleLabel: QLabel *
    - rulesText: QLabel *
    - gameOverTop10Layout: QVBoxLayout *
    - congratulationsMessage: QLabel *
    - scoresLabel: QLabel *
    - scoreLabelGameOver: QLabel *
    - gameOverLabel: QLabel *
    - startGameButton: QPushButton *
    - rulesButton: QPushButton *
    - quitGameButton: QPushButton *
    - resumeButton: QPushButton *
    - quitToMainButton: QPushButton *
    - quitToMainButton2: QPushButton *
    - goBackButton: QPushButton *
    - submitScoreButton: QPushButton *
    - nameInput: QLineEdit *
    - itsLevelNumberText: QLabel *
    - itsLevel: Level *
    - itsPlayer: Player *
    - itsGame: Game *
    - itsTimer: QTimer *
    - itsStartLevelTimer: QTimer *
    - itsLevelTimer: QTimer *
    - timeRemaining: long long
    + HMI(itsPlayer: Player *, game: Game *, parent: QWidget = nullptr)
    + setLevel(level: Level *)
    + displayLevelNumber()
    + getTimerRemainingTime(): int
    + displayMainMenu(highscores: std::vector<std::pair<std::string, unsigned int>>)
    + displayPauseMenu()
    + displayGameOverMenu()
    + displayGameOverMenuTOP10()
    + displayGame()
    + startGame()
    + displayRules()
    + close()
    + resume()
    + leave()
    + startLevel()
    + levelTimeout()
    + refreshAll()
    + gameLoop()
    + stopGame()
    + submitScore()
}

class Accelerator
{
+ Accelerator(height : short, width : short, sprite : QPixmap *)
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
+ Level(levelFilePath : string, tileSet : TileSet *)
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
+ loadScores() : vector<pair<string , uint>*>*
+ saveScore(theName : string, theScore : unsigned int): void
}

class Game
{
- itsTileSet : TileSet*
- itsPlayer : Player*
- itsScore : unsigned int
- itsLevel : Level*
- itsHMI : HMI*
- isInPause : bool
- itsEllapsedTime : double
+ Game()
+ checkAllCollid() : void
+ colBtwPlayerAndEnemy(thePlayer : Player*, theEnemy : Enemy*) : void
+ colBtwEnemyAndEnemy(theFirstEnemy : Enemy*,theSecondEnemy : Enemy*) : void
+ colBtwEnemyAndBlock(theEnemy : Enemy*, theBlock : Block*) : void
+ colBtwPlayerAndBlock(thePlayer : Player*, theBlock : Block*) : void
+ colBtwEnemyAndDespawner(theEnemy : Enemy*, theDespawner : Despawner*) : void
+ isLevelFinished() : bool
+ moveAll() : void
+ isOnTop(entity : Entity *, block : Block *) : bool
+ collid(entity1 : Entity *, entity2 : Entity *) : bool
+ onLeftKeyPressed() : void
+ onRightKeyPressed() : void
+ onUpKeyPressed() : void
+ onLeftKeyReleased() : void
+ onRightKeyReleased() : void
+ onGamePaused() : void
+ onGameResumed() : void
+ onGameStart() : void
+ gameLoop() : void
}

class TileSet
{
- itsPlayerTile : QPixmap*
- itsBlockTilesList[2] : QPixmap*
- itsGroundTile : QPixmap*
- itsEnemyTilesList[2] : QPixmap*
- itsSpawnerTilesList[2] : QPixmap*
- itsDespawnerTilesList[2] : QPixmap*
+ TileSet(aFilePath : string) : QPixmap*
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
+ Giant (height : short, width : short, sprite : QPixmap *)
}

class Freezer
{
+ Freezer (height : short, width : short, sprite : QPixmap *)
+ move() : void
}

Standard --|> Enemy
Jumper --|> Enemy
Accelerator --|> Enemy
Giant --|> Enemy
Freezer --|> Enemy
Block --|> Enemy
Player --|> Entity
Spawner --|> Entity
Spawner --> Enemy
Despawner --|> Entity
Despawner --> Spawner
Despawner --> Enemy
Enemy --|> Entity
Game *-- TileSet
Game *-- Player
Game *-- Level
Game *-- HMI
HMI --> Level
HMI --> Player
Level *-- Enemy
Level *-- Block
Level *-- Spawner
Level *-- Despawner
Level *-- TileSet
HMI --> DB_Score
Money --> MoneyType
HMI --> HMISTATE
Enemy --> EnemyType
Level --> Sides
Level *-- Money

@enduml
```