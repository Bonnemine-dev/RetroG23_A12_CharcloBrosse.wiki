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

opt Remaining Enemies Exist
    itsLevel -> itsLevel: getItsRemainingEnemies()
    itsLevel -> itsEllapsedTime: >= itsLevel.getItsEnemyAppearsTimes().at(pos)

    alt Enemy Appears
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
    else No Enemy Appears
        itsLevel -> itsEllapsedTime: < itsLevel.getItsEnemyAppearsTimes().at(pos)
        itsEllapsedTime -> Game: itsEllapsedTime = 0
    end

    Game -> itsLevel: getItsRemainingEnemies().size()

    alt Game Over
        itsLevel -> itsPlayer: getItsLivesNb()
        itsPlayer -> itsLevel: getItsEnemiesList()
        itsPlayer -> itsLevel: getItsRemainingEnemies()
        itsPlayer -> itsPlayer: getItsLivesNb()

        alt All Enemies Eliminated
            itsLevel -> itsLevel: getItsEnemiesList()
            itsLevel -> itsLevel: getItsRemainingEnemies()
            itsLevel -> itsLevel: empty()
            itsPlayer -> itsHMI: stopGame()
        else Continue Game
            itsPlayer -> itsHMI: stopGame()
        end
    else Continue Game
        itsLevel -> Game: checkAllCollid()
        Game -> Game: moveAll()
        Game -> itsHMI: refreshAll()
        Game -> Game: countJump = countJump - 1
    end
end

deactivate itsLevel
deactivate itsPlayer
deactivate itsHMI
deactivate Game
@enduml
```