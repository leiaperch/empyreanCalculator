<h1 align="center">Calculateur de reliques</h1>

<p align="center">Équilibrer les reliques d'un jeu de rôle avant de les donner aux joueurs.<br>
<a href="https://leiaperch.github.io/empyreanCalculator/">Ouvrir le calculateur</a></p>

![Écran principal : statistiques du porteur, de la cible et résultat du combat](docs/images/calculateur.jpg)

Sur Empyrean, une relique a un effet passif et deux effets actifs. Il est difficile de savoir à l'œil si l'une est plus forte que l'autre. Le calculateur donne une valeur à chaque effet à partir des chances de toucher et des dégâts moyens, puis la compare à un budget.

- Statistiques du porteur et de la cible, avec avantage ou désavantage sur chaque jet
- Création d'une relique : 20 % du budget pour le passif, 40 % pour chacun des deux actifs
- Verdict pour chaque effet, avec l'écart au budget
- Comparaison avec les reliques existantes, une par une ou toutes ensemble
- Simulation dans de mauvaises, moyennes et bonnes conditions
- Tutoriel pas à pas au premier lancement

![Tableau qui compare une relique aux autres](docs/images/comparateur.jpg)

## Comment il compte

```mermaid
flowchart LR
    S["Statistiques<br>porteur et cible"] --> D["Probabilités<br>de chaque jet"]
    D --> V["Valeur moyenne<br>par action"]
    E["Effets de la relique"] --> V
    V --> B{"Budget<br>20 / 40 / 40"}
    B --> R["Verdict et écart"]
```

Le calcul énumère les résultats possibles des dés : le même réglage donne toujours le même chiffre.

## Lancer le projet

Tout tient dans `index.html`, sans installation : ouvrir le fichier dans un navigateur suffit. Les reliques créées restent dans le navigateur.

## Crédits

Conception et code : Léïa Percherancier.
