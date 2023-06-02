![Diagramme de cas d'utilisation](https://forge.iut-larochelle.fr/va-falloir-brosser/retrog23_a12_charclobrosse/-/wikis/Diagramme-de-Cas-d'Utilisation)

```mermaid
%%{init: { 'logLevel': 'debug', 'theme': 'forest' } }%%
      gitGraph
        commit
        commit
        branch dev
        commit id: "creation de la structure du projet"
        branch Kevin
        commit
        commit
        commit
        checkout dev
        branch Melvin
        commit
        commit
        commit
        checkout dev
        branch Arthur
        commit
        commit
        commit
        checkout dev
        branch Tom
        commit
        commit
        commit
        checkout dev
        branch Erwan
        commit
        commit
        commit
        checkout dev
        merge Melvin
        merge Kevin
        merge Tom
        merge Erwan
        merge Arthur
        checkout main
        merge dev id: "V1"
```