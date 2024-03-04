[-> Home](Home)
```plantuml
@startuml
title Game Loop - CharcloBrosse

actor Game
participant itsEllapsedTime
participant itsLevel
participant itsPlayer
participant itsHMI

Game -> itsEllapsedTime: += 0.016
Game -> itsLevel: getItsRemainingEnemies().size()
    opt Enemy Remaining Appears
    itsLevel -> Game: appears(enemy)
    Game -> itsLevel: getItsSpawnerList()
    itsLevel -> itsLevel: getItsEnemyAppearsSides().at(pos)
    itsLevel -> itsLevel: getItsRemainingEnemies().at(pos)
    itsLevel -> itsLevel: appears(enemy)
    itsLevel -> itsLevel: setItsXSpeed(-STANDARD_ENEMY_SPEED)
    itsLevel -> itsLevel: switch(side)
    
    alt side = LEFT
        itsLevel -> itsLevel: getItsSpawnerList().at(0)
        itsLevel -> itsLevel: appears(enemy)
    else side = RIGHT
        itsLevel -> itsLevel: getItsSpawnerList().at(1)
        itsLevel -> itsLevel: appears(enemy)
    end
    itsLevel -> itsLevel: appears(enemy)
    itsEllapsedTime -> Game: itsEllapsedTime = 0
end

itsLevel -> Game: checkAllCollid()
Game -> Game: moveAll()
Game -> itsHMI: refreshAll()
Game -> Game: countJump = countJump - 1

Game -> itsLevel: getItsRemainingEnemies().size()
Game -> itsPlayer: getItsLivesNb()

opt Game Over : no life or enemy left
    Game -> itsHMI: stopGame()
end

deactivate itsLevel
deactivate itsPlayer
deactivate itsHMI
deactivate Game
@enduml
```