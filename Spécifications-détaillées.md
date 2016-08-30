# Spécifications détaillées
## Outils de développements
### IDE
* Intellij (JetBrain)
* Utilisation de libGDX

## 1. La map
* La map sera créé avec le logiciel Tiled map editor. On commencera par créer un niveau assez simple avec un sol et quelques obstacles. Puis une fois que les fonctions importantes auront été implémentées, on imaginera des niveaux une peu plus élaboré.
* Le niveau est sauvegardé au format tmx et est intégré au jeu. On récupère les différents layer (un pour les collisions, un pour le décor). On peut prévoir un autre layer d’objet si l’on implémente les bonus.

## 2. Déplacements
* Les déplacements se font avec les touches “WASD”, W pour sauter, A pour aller à gauche, S pour s’accroupir ou faire une roulade (encore à déterminer), et D pour aller à droite.
* On applique un vecteur vitesse à l’objet runner (personnage) pour le faire avancer (vecteur positif en x pour aller à droite et négatif en x pour aller à gauche…)
* Lors d’un déplacement la caméra suit le personnage et elle n’affiche qu’une zone autour du personnage.

## 3. Animations
* Les animations sont une suite de sprite qui lors d’un défilement des sprites donne une impression de mouvement. On a donc besoin de trouver, ou dessiner chaque sprite.
* Les différentes actions de déplacement activent une animation on peut aussi imaginer avoir une animation lorsque le personnage se heurte à un obstacle( par exemple si il y a un mur le personnage ne marche pas sur place).
* Une machine d’état définit le fonctionnement des animations  (voir plus bas: “Déroulement d’une partie” )
Le personnage sera représenté au moyen d’un stickman.

## 4. Collisions
* Le moteur physique box2d intégré à libGDX gère les collisions..
* Les objets avec lesquels le joueur pourra entrer en collision sont le sol et les différents obstacle placé tout au long du parcours.

## 5. Gravité
* Gérée par box2d
* Les objets sont déclaré comme corps dynamiques (physique) et ajouté dans un ‘world’ qui a une certaine gravité.

## 6. Interfaces
* L’interface de base sera très simple, un menu pause et un timer pour indiquer le temps passé dans le niveau. 

## Déroulement d’une partie
Au lancement d’un niveau le joueur apparaît tout à gauche du niveau, il doit parcourir le plus vite possible et se rendre à l’arrivée symbolisé par une texture (à déterminer).

### Animations


![](https://github.com/llmmg/Runner/blob/master/Conception/StateDiagramRunner.png)