```plantuml
@startuml
title Game Loop - CarcloBrosse

actor Game
participant itsLevel
participant itsEllapsedTime
participant itsPlayer
participant itsHMI

Game -> Game: gameLoop()

Game -> itsEllapsedTime: += 0.016

alt Remaining Enemies Exist
    itsLevel -> itsEllapsedTime: >= itsLevel.getItsEnemyAppearsTimes().at(pos)

    alt Enemy Appears
        itsLevel -> Game: appears(enemy)
        Game -> itsLevel: getItsSpawnerList()
        itsLevel -> itsLevel: getItsEnemyAppearsSides().at(pos)
        itsLevel -> itsLevel: getItsRemainingEnemies().at(pos)
        itsLevel -> itsLevel: appears(enemy)
        itsLevel -> itsLevel: setItsXSpeed(-STANDARD_ENEMY_SPEED)
        itsLevel -> itsLevel: switch(side)
        itsLevel -> itsLevel: getItsSpawnerList().at(0)
        itsLevel -> itsLevel: getItsSpawnerList().at(1)
        itsLevel -> itsLevel: appears(enemy)
    else No Enemy Appears
        itsLevel -> itsEllapsedTime: < itsLevel.getItsEnemyAppearsTimes().at(pos)
        itsEllapsedTime -> Game: itsEllapsedTime = 0
    end

    itsLevel -> itsLevel: getItsRemainingEnemies().size()

    alt Game Over
        itsLevel -> itsPlayer: getItsLivesNb()

        alt Game Over Condition
            itsPlayer -> itsLevel: getItsEnemiesList()
            itsPlayer -> itsLevel: getItsRemainingEnemies()
            itsPlayer -> itsLevel: empty()
            itsPlayer -> itsPlayer: getItsLivesNb()
            itsPlayer -> itsHMI: stopGame()
        else Continue Game
            itsPlayer -> itsLevel: getItsEnemiesList()
            itsPlayer -> itsLevel: getItsRemainingEnemies()
            itsPlayer -> itsPlayer: getItsLivesNb()
        end
    else Continue Game Loop
        itsLevel -> Game: checkAllCollid()
        Game -> Game: moveAll()
        Game -> itsHMI: refreshAll()
        Game -> itsHMI: stopGame()
    end

@enduml
```