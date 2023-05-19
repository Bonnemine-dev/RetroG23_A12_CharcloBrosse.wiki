```plantuml
left to right direction
actor Joueur
actor DataBaseTop10
rectangle Jeu {
   Joueur-- (Consulter le top 10 des meilleurs scores)
   (Consulter le top 10 des meilleurs scores) .> (Revenir au menu) : extends
   Joueur-- (Consulter les règles du jeu)
   (Consulter les règles du jeu) .> (Revenir au menu) : extends
   Joueur-- (Démarrer une partie de CharcloBrosse)
   (Démarrer une partie de CharcloBrosse) .> (Ramasser des pièces/billets) : extends
   (Démarrer une partie de CharcloBrosse) .> (Eliminer des ennemis) : extends
   (Démarrer une partie de CharcloBrosse) .> (Obtenir un score supérieur à celui du 10ème dans le top 10) : extends
   (Obtenir un score supérieur à celui du 10ème dans le top 10) .> (Inscrire son nom et score dans le top 10) : include
   (Consulter le top 10 des meilleurs scores) -- DataBaseTop10
   (Inscrire son nom et score dans le top 10) -- DataBaseTop10
}
```