[-> Home](Home)
```plantuml
@startuml

class Entity {
    # itsRect: QRect
    # itsX: short
    # itsY: short
    # itsLoopCounter: unsigned short *
    + Entity(x: short, y: short, height: short, width: short)
    + ~Entity()
    + getItsX(): short
    + getItsY(): short
    + getItsHeight(): short
    + getItsWidth(): short
    + display(painter: QPainter *)
    + getItsRect(): QRect *
    + setX(newX: short)
    + setY(newY: short)
}

class Spawner {
    - itsDirection: Direction
    - itsSpritesList: std::array<QPixmap *,2> *
    + Spawner(x: short, y: short, height: short, width: short, theSpritesList: std::array<QPixmap *,2> *, theDirection: Direction)
    + display(painter: QPainter *)
    + appears(enemy: Enemy *)
}

class Despawner {
    - itsDirection: Direction
    - itsSpawner: Spawner *
    - itsSpritesList: std::array<QPixmap *,2> *
    + Despawner(spawner: Spawner *, x: short, y: short, height: short, width: short, theSpritesList: std::array<QPixmap *,2> *, theDirection: Direction)
    + display(painter: QPainter *)
    + disappear(enemy: Enemy *)
}

enum MenuState {
    MAINMENU,
    PAUSEMENU,
    GAMEOVER,
    GAMEOVER_TOP10,
    GAME
}

enum MoveX {
    NONE,
    RIGHT_X,
    LEFT_X
}

enum EnemyType {
    STANDARD,
    ACCELERATOR,
    GIANT
}

enum BlockType {
    BRICK,
    GROUND,
    OBSTACLE,
    POW
}

enum Direction {
    EAST,
    WEST
}

enum MoneyType {
    RED,
    YELLOW,
    BILL
}

enum Sides {
    LEFT,
    RIGHT
}

class Block {
    - itsState: bool
    - itsCounter: unsigned short
    - itsType: BlockType
    - itsSpritesList: std::array<QPixmap*, 6> *
    + Block(x: short, y: short, height: short, width: short, theSpritesList: std::array<QPixmap *, 6> *, theBlockType: BlockType)
    + Block(x: short, y: short, height: short, width: short, theBlockType: BlockType)
    + ~Block()
    + getItsState(): bool
    + display(painter: QPainter *)
    + setItsState(newItsState: bool)
    + increment()
    + getItsCounter(): unsigned short
    + setItsCounter(newItsCounter: unsigned short)
    + getItsType(): BlockType
}

class Player {
    - itsLivesNb: short
    - itsXSpeed: short
    - itsYSpeed: short
    - isOnTheGround: bool
    - itsRemaningJumpMove: unsigned short
    - itsRemaningComboTicks: unsigned short
    - comboValue: unsigned short
    - itsCurrentMove: MoveX
    - itsNextMove: MoveX
    - itsSpritesList: std::array<QPixmap*, 12> *
    + Player(x: short, y: short, height: short, width: short, theSpritesList: std::array<QPixmap*, 12> *, theLoopCounter: unsigned short *)
    + display(painter: QPainter *)
    + getItsState(): bool
    + move()
    + setItsXSpeed(newItsXSpeed: short)
    + setItsYSpeed(newItsYSpeed: short)
    + setItsLivesNb(newItsLivesNb: unsigned short)
    + getItsLivesNb(): unsigned short
    + getItsXSpeed(): short
    + getItsYSpeed(): short
    + setIsOnTheGround(newIsOnTheGround: bool)
    + getIsOnTheGround(): bool
    + getItsRemaningJumpMove(): unsigned short
    + setItsRemaningJumpMove(newItsRemaningJumpMove: unsigned short)
    + setItsCurrentMove(newItsCurrentMove: MoveX)
    + setItsNextMove(newItsNextMove: MoveX)
    + getItsAnimCounter(): short
    + setItsAnimCounter(newItsAnimCounter: short)
    + getItsRemaningComboTicks(): unsigned short
    + setItsRemaningComboTicks(newItsRemaningComboTicks: unsigned short)
    + getComboValue(): unsigned short
    + setComboValue(newComboValue: unsigned short)
}
class Money {
    - itsSpritesList: std::array<std::array<QPixmap*, 2>*, 3> *
    - itsMoneyType: MoneyType
    + Money(type: MoneyType, x: short, y: short, height: short, width: short, theSpritesList: std::array<std::array<QPixmap*, 2>*, 3> *)
    + getItsMoneyType(): MoneyType
    + display(painter: QPainter *)
}

@startuml

class Enemy {
    # itsXSpeed: short
    # itsYSpeed: short
    # itsState: bool
    # itsNumberLoopKO: short
    # itsType: EnemyType
    # isOnTheGround: bool
    + Enemy(height: short, width: short)
    + ~Enemy()
    + display(painter: QPainter *)
    + getItsXSpeed(): short
    + getItsYSpeed(): short
    + getItsState(): bool
    + getItsType(): EnemyType
    + setItsXSpeed(newItsXSpeed: short): void
    + setItsYSpeed(newItsYSpeed: short): void
    + setItsState(newItsState: bool): void
    + move(): void
    + setIsOnTheGround(newIsOnTheGround: bool): void
    + getIsOnTheGround(): bool
    + getItsNumberLoopKO(): short
    + setItsNumberLoopKO(newItsNumberLoopKO: short): void
}

class Standard {
    + itsSpritesList: std::array<QPixmap *,12>*
    + Standard(height: short, width: short, theSpritesList: std::array<QPixmap *,12>*)
    + display(painter: QPainter *)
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

class Accelerator {
    + itsSpritesList: std::array<std::array<QPixmap *,12>*, 3>*
    + itsSpeedState: short
    + Accelerator(height: short, width: short, theSpritesList: std::array<std::array<QPixmap *,12>*, 3>*)
    + display(painter: QPainter *)
    + addItsSpeedState()
    + getItsSpeedState() const
}

class Level {
    - itsId: unsigned short
    - itsMinDelay: unsigned short
    - itsMaxDelay: unsigned short
    - itsLevelFile: std::string
    - itsBlockList: std::vector<Block *>
    - itsEnemiesList: std::vector<Enemy *>
    - itsRemainingEnemies: std::vector<Enemy *>
    - itsSpawnerList: std::vector<Spawner *>
    - itsDespawnerList: std::vector<Despawner *>
    - itsMoneyList: std::vector<Money *>
    - itsEnemyAppearsTimes: std::vector<unsigned short>
    - itsEnemyAppearsSides: std::vector<Sides>
    - itsTimerTime: int
    - active: bool
    + Level(levelFilePath: std::string, tileSet: TileSet *)
    + ~Level()
    + getItsBlockList() const: std::vector<Block *>
    + getItsEnemiesList() const: std::vector<Enemy *>
    + getItsSpawnerList() const: std::vector<Spawner *>
    + getItsDespawnerList() const: std::vector<Despawner *>
    + display(painter: QPainter *)
    + removeEnemy(enemy: Enemy *)
    + removeMoney(money: Money *)
    + getItsId() const: unsigned short
    + getItsMinDelay() const: unsigned short
    + getItsMaxDelay() const: unsigned short
    + getItsEnemyAppearsTimes() const: std::vector<unsigned short>
    + getItsEnemyAppearsSides() const: std::vector<Sides>
    + getItsRemainingEnemies() const: std::vector<Enemy *>
    + appears(enemy: Enemy *)
    + activate()
    + isActive(): bool
    + desactivate()
    + getItsTimerTime() const: int
    + getItsMoneyList() const: std::vector<Money *>
}

class DB_Score {
    + DB_Score()
    + loadScores(): std::vector<std::pair<std::string, unsigned int>>
    + saveScore(theName: std::string, theScore: unsigned int)
    + isInTop10(theScore: unsigned int): bool
}


@startuml

class Game {
    - tileSetPath: std::string
    - itsTileSet: TileSet*
    - itsPlayer: Player*
    - itsScore: unsigned int
    - itsMoney: unsigned int
    - itsLevel: Level*
    - itsHMI: HMI*
    - isInPause: bool
    - itsEllapsedTime: double
    - itsLoopCounter: unsigned short int
    - currentLevel: short
    - currentTier: short
    - running: bool
    - isBlockPOWHitted: bool
    - cheminBG: QString

    + checkAllCollid()
    + colBtwPlayerAndEnemy(thePlayer: Player*, theEnemy: Enemy*)
    + colBtwEnemyAndEnemy(theFirstEnemy: Enemy*, theSecondEnemy: Enemy*)
    + colBtwEnemyAndBlock(theEnemy: Enemy*, theBlock: Block*)
    + colBtwPlayerAndBlock(thePlayer: Player*, theBlock: Block*)
    + colBtwEnemyAndDespawner(theEnemy: Enemy*, theDespawner: Despawner*)
    + colBtwPlayerAndObstacle(thePlayer: Player*)
    + colBtwPlayerAndBlockPOW(thePlayer: Player*, theBlock: Block*)
    + colBtwPlayerAndMoney(theMoney: Money*)
    + isLevelFinished(): bool
    + moveAll()
    + isOnTop(entity1: Entity*, entity2: Entity*): bool
    + collid(entity1: Entity*, entity2: Entity*): bool
    + Game()
    + onLeftKeyPressed()
    + onRightKeyPressed()
    + onUpKeyPressed()
    + onLeftKeyReleased()
    + onRightKeyReleased()
    + onGamePaused()
    + onGameResumed()
    + onGameStart()
    + checkTier(): int
    + openLevel()
    + levelTimeout()
    + getItsScore(): unsigned int
    + getItsPlayer(): Player*
    + getItsMoney(): unsigned int
    + setItsMoney(newItsMoney: unsigned int)
    + spawnPlayer()
    + getItsTileSet(): TileSet*
    + getCheminBG(): QString
    + getCurrentTier(): short
    + gameLoop()

    + onGamePaused(): void [slot]
    + onGameResumed(): void [slot]
    + onGameStart(): void [slot]
}

class TileSet {
    - itsPlayerTilesList: std::array<QPixmap*, 12>
    - itsEnnemyStandardTilesList: std::array<QPixmap*, 12>
    - itsEnnemyAcceleratorTilesList: std::array<std::array<QPixmap*, 12>*, 3>
    - itsEnnemyGiantTilesList: std::array<QPixmap*, 12>
    - itsEnnemyJumperTilesList: std::array<QPixmap*, 12>
    - itsEnnemyFreezerTilesList: std::array<QPixmap*, 12>
    - itsBlockTilesList: std::array<QPixmap*, 6>
    - itsNoTextureTile: QPixmap*
    - itsBackground: QPixmap*
    - itsMoneyTilesList: std::array<std::array<QPixmap*, 2>*, 3>
    - itsSpawnerTilesList: std::array<QPixmap*, 2>
    - itsDespawnerTilesList: std::array<QPixmap*, 2>

    + TileSet(aTileSetFilePath: std::string)
    + ~TileSet()
    + getItsNoTextureTile(): QPixmap*
    + getItsBackground(): QPixmap*
    + getItsPlayerTilesList(): std::array<QPixmap*, 12>*
    + getItsEnnemyStandardTilesList(): std::array<QPixmap*, 12>*
    + getItsEnnemyAcceleratorTilesList(): std::array<std::array<QPixmap*, 12>*, 3>*
    + getItsEnnemyGiantTilesList(): std::array<QPixmap*, 12>*
    + getItsEnnemyJumperTilesList(): std::array<QPixmap*, 12>*
    + getItsEnnemyFreezerTilesList(): std::array<QPixmap*, 12>*
    + getItsBlockTilesList(): std::array<QPixmap*, 6>*
    + getItsMoneyTilesList(): std::array<std::array<QPixmap*, 2>*, 3>*
    + getItsSpawnerTilesList(): std::array<QPixmap*, 2>*
    + getItsDespawnerTilesList(): std::array<QPixmap*, 2>*

}

class Giant {
    - itsSpritesList: std::array<QPixmap *,12>*

    + Giant(height: short, width: short, theSpritesList: std::array<QPixmap *,12>*)
    + display(painter: QPainter*)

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
Block --|> Entity
Player --|> Entity
Spawner --|> Entity
Spawner --> Enemy
Despawner --|> Entity
Despawner --> Spawner
Despawner --> Enemy
Enemy --|> Entity
Player --> MoveX
Block --> BlockType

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
HMI --> MenuState
Enemy --> EnemyType
Level --> Sides
Level *-- Money

@enduml
```