[-> Home](Home)
```plantuml
@startuml
title Game Loop - CarcloBrosse

actor Game
participant itsEllapsedTime
participant itsLevel
participant itsPlayer
participant itsHMI

Game -> itsEllapsedTime: += 0.016

alt Remaining Enemies Exist
    itsLevel -> itsLevel: getItsRemainingEnemies()
    itsLevel -> itsEllapsedTime: >= itsLevel.getItsEnemyAppearsTimes().at(pos)

    alt Enemy Appears
        itsLevel -> itsLevel: getItsRemainingEnemies().at(pos)
        itsLevel -> itsLevel: getItsEnemyAppearsSides().at(pos)
        itsLevel -> itsLevel: getItsEnemyAppearsTimes().empty()
        itsEllapsedTime -> itsLevel: >= itsLevel.getItsEnemyAppearsTimes().at(pos)

        alt Enemy Appears Condition
            itsLevel -> itsLevel: getItsSpawnerList().at(0)
            itsLevel -> itsLevel: getItsSpawnerList().at(1)
            itsLevel -> itsLevel: appears(enemy)
            itsLevel -> itsLevel: setItsXSpeed(-STANDARD_ENEMY_SPEED)
            itsLevel -> itsLevel: switch(side)
            itsLevel -> itsLevel: appears(enemy)
            itsLevel -> itsLevel: setItsXSpeed(-STANDARD_ENEMY_SPEED)
        else No Enemy Appears
            itsLevel -> itsEllapsedTime: < itsLevel.getItsEnemyAppearsTimes().at(pos)
            itsEllapsedTime -> Game: itsEllapsedTime = 0
        end
    else No Remaining Enemies
        itsLevel -> itsLevel: getItsRemainingEnemies().size()
        itsLevel -> itsLevel: getItsEnemyAppearsTimes().empty()
    end

    Game -> itsLevel: getItsEnemiesList()
    itsLevel -> itsPlayer: getItsLivesNb()

    alt Game Over
        itsLevel -> itsPlayer: getItsEnemiesList()
        itsLevel -> itsPlayer: getItsRemainingEnemies()
        itsPlayer -> itsLevel: empty()
        itsPlayer -> itsPlayer: getItsLivesNb()
        itsPlayer -> itsHMI: stopGame()
    else Continue Game
        Game -> Game: checkAllCollid()
        Game -> Game: moveAll()
        Game -> itsHMI: refreshAll()
        itsPlayer -> Game: countJump = countJump - 1
        itsLevel -> itsPlayer: getItsLivesNb()
    end
end

deactivate itsLevel
deactivate itsPlayer
deactivate itsHMI
deactivate Game
@enduml
```