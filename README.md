# ECE Badland

Projet de jeu en C inspire de Badland, realise en equipe de 4 pendant les cours d'informatique a l'ECE.

Le joueur controle un petit dragon dans un univers en scrolling horizontal. L'objectif est de traverser les niveaux en evitant les obstacles, en utilisant les bonus, et en atteignant la fin du parcours.

## Apercu

![Niveau 1](docs/screenshots/level-1.png)

![Niveau 2](docs/screenshots/level-2.png)

![Niveau 3](docs/screenshots/level-3.png)

## Fonctionnalites

- Jeu 2D en C avec Allegro 4.
- Trois niveaux avec decors differents et scrolling horizontal.
- Detection de collisions par analyse des pixels du decor.
- Systeme de bonus et malus : clones, vitesse, taille, immunite, obstacles dynamiques.
- Checkpoints pour reprendre la progression.
- Menus, saisie du nom du joueur, ecrans de victoire et de defaite.

## Technologies

- Langage : C
- Bibliotheque graphique : Allegro 4.4
- Build : CMake / MinGW

## Structure du projet

```text
.
|-- main.c
|-- menu.c / menu.h
|-- scroll.c / scroll.h
|-- personnage.c / personnage.h
|-- bonus.c / bonus.h
|-- checkpoint.c / chekpoint .h
|-- jeuniv1.c / jeuniv1.h
|-- jeuniv2.c / jeuniv2.h
|-- jeuniv3.c / jeuniv3.h
|-- pic.c / pic.h
|-- CMakeLists.txt
|-- cmake-build-debug/
|   |-- assets BMP
|   |-- projetbadland.exe
|-- docs/screenshots/
```

## Lancer le projet

Le projet a ete developpe sous Windows avec MinGW et Allegro 4.4.

Pour lancer directement la version fournie, ouvrir `cmake-build-debug/projetbadland.exe` depuis le dossier `cmake-build-debug`, afin que les fichiers `.bmp` soient trouves par le programme.

Pour reconstruire le projet :

```bash
cmake -S . -B build -G "MinGW Makefiles"
cmake --build build
```

Le programme charge ses images avec des chemins relatifs. Si vous reconstruisez dans un autre dossier, copiez les assets `.bmp` a cote de l'executable genere, ou lancez l'executable depuis un dossier contenant ces assets.

## Commandes

- `Espace` : faire voler le dragon / demarrer une action selon l'ecran.
- `B` : retour au menu depuis certains ecrans.
- `Echap` : quitter.
- `Entree` : valider la saisie du nom.

## Contexte

Ce projet a ete realise dans le cadre d'un cours d'informatique a l'ECE, par une equipe de 4 etudiants : Rosano, Suhr, Hasanov et Zribi.
