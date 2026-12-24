[En Construction] [English Version in Construction : README_ENGLISH.md]

# Crossy Road — PPII S6

Dans ce projet de cours, nous avons développé un jeu de type Crossy Road en C, avec SDL. C’est un travail de groupe.

Le jeu comprend un menu, une version textuelle au tour par tour, des versions SDL 2D et isométriques, un joueur virtuel, un magasin, une base de scores, une campagne et des réglages de son et de langue.

## Langages utilisés

- C
- Makefile

## Images

![Référence visuelle Crossy Road](docs/crossy-road-revenue.webp)

Cette image montre le principe visuel du jeu de référence : un personnage traverse une route à plusieurs voies, entre des voitures et des camions.

![Planche du personnage](docs/sprite.png)

Cette planche montre le personnage pixel art de face, de dos et de profil, sur plusieurs frames de marche.

![Menu manuscrit](docs/menu.png)

Ce menu affiche PLAY, SETTINGS, SHOP, CREDITS et QUITTER, avec le message « BIEN À VOUS ».

![Écran menu](docs/menuvf.png)

Cet écran montre le menu du jeu, avec le titre MENU, des colonnes, des véhicules et trois personnages en bas.

![Personnages isométriques](docs/joueur_iso.png)

Cette planche montre plusieurs personnages isométriques, chacun dans plusieurs directions.

![Terrains isométriques](docs/terrain_iso.png)

Cette image montre quatre cases de terrain : sable, herbe, pavés et eau.

![Chiffres du score](docs/score.png)

Cette planche montre les chiffres blancs utilisés pour afficher le score.

![Répartition du travail](docs/Workload.png)

Ce schéma répartit le travail du groupe : base de données, menus, textures, sons, campagne, boucle de jeu, IA et documents.

![Structures du jeu](docs/typages.png)

Ce schéma présente les structures du jeu : actions, directions, grille, lignes, obstacles, joueur et pièces.

## Membres

- Emma Jimenez Piquemal
- Tom Pourret
- EleaRose Thomas
- Elise Klein
- Sylvain WOZNY

Ce n’est pas un travail solo.

## Rôle

J’ai créé l’IA, conçu les structures, créé des sprites, fait du debug et participé au game design.

Ce projet n’est pas vibecodé.

## Pour lancer

[TOVERIFY]

- Installer les requirements
- Lancer `make run_menu`
- Rentrer un pseudo

```bash
make run_menu
```

Le Makefile définit aussi d’autres cibles, notamment `make run`, `make txt`, `make run_sdl` et `make run_ai`.

## Mise en avant

Le projet réunit jeu jouable, rendu SDL, sprites et joueur virtuel dans une même application C.
