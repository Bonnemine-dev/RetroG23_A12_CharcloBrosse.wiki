```plantuml
left to right direction

actor Joueur
actor DataBaseTop10
actor RèglesDuJeu

rectangle CharcloBrosseMenu {

   rectangle Top10 {
      Joueur-- (Consulter le top 10 des meilleurs scores)
      (Obtenir un score supérieur à celui du 10ème dans le top 10) .> (Inscrire son nom et score dans le top 10) : include
      (Consulter le top 10 des meilleurs scores) -- DataBaseTop10
      (Inscrire son nom et score dans le top 10) -- DataBaseTop10
   }
   
   (Consulter le top 10 des meilleurs scores) .> (Revenir au menu) : extends

   rectangle Jeu {
      Joueur-- (Démarrer une partie de CharcloBrosse)
      (Démarrer une partie de CharcloBrosse) .> (Se déplacer vers gauche ou droite et sauter) : extends
      (Se déplacer vers gauche ou droite et sauter) .> (Ramasser des pièces/billets) : extends
      (Se déplacer vers gauche ou droite et sauter) .> (Eliminer des ennemis) : extends
      (Se déplacer vers gauche ou droite et sauter) .> (Déclencher le bouton "POW") : extends
      (Déclencher le bouton "POW") .> (Eliminer des ennemis) : extends
      (Démarrer une partie de CharcloBrosse) .> (Obtenir un score supérieur à celui du 10ème dans le top 10) : extends
      (Démarrer une partie de CharcloBrosse) .> (Faire pause) : extends
      (Démarrer une partie de CharcloBrosse) .> (Revenir au menu) : extends
   }

   rectangle Règles {
      Joueur-- (Consulter les règles du jeu)
      (Consulter les règles du jeu) .> (Revenir au menu) : extends
      (Consulter les règles du jeu) -- RèglesDuJeu
   }
}
```