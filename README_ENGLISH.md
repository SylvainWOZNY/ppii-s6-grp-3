# Crossy Road — PPII S6

[Under construction] [French version: README.md]

In this course project, we developed a Crossy Road-style game in C, with SDL. This is a group project.

The game includes a menu, a turn-based text version, 2D and isometric SDL versions, a virtual player, a shop, a score database, a campaign, and sound and language settings.

## Languages used

- C
- Makefile

## Images

![Crossy Road visual reference](docs/crossy-road-revenue.webp)

This image shows the visual idea of the reference game: a character crosses a multi-lane road, between cars and trucks.

![Character sprite sheet](docs/sprite.png)

This sheet shows the pixel-art character from the front, the back, and the side, across several walking frames.

![Handwritten menu](docs/menu.png)

This menu shows PLAY, SETTINGS, SHOP, CREDITS, and QUITTER, with the message “BIEN À VOUS”.

![Menu screen](docs/menuvf.png)

This screen shows the game menu, with the title MENU, columns, vehicles, and three characters at the bottom.

![Isometric characters](docs/joueur_iso.png)

This sheet shows several isometric characters, each facing several directions.

![Isometric terrain](docs/terrain_iso.png)

This image shows four terrain tiles: sand, grass, paving stones, and water.

![Score digits](docs/score.png)

This sheet shows the white digits used to display the score.

![Work breakdown](docs/Workload.png)

This diagram splits the group’s work: database, menus, textures, sounds, campaign, game loop, AI, and documents.

![Game structures](docs/typages.png)

This diagram shows the game structures: actions, directions, grid, rows, obstacles, player, and pieces.

## Members

- Emma Jimenez Piquemal
- Tom Pourret
- EleaRose Thomas
- Elise Klein
- Sylvain WOZNY

This is not a solo project.

## Role

I created the AI, designed the structures, created sprites, debugged, and took part in the game design.

This project was not vibe-coded.

## How to run

[TOVERIFY]

- Install the requirements
- Run `make run_menu`
- Enter a nickname

```bash
make run_menu
```

The Makefile also defines other targets, including `make run`, `make txt`, `make run_sdl`, and `make run_ai`.

## Highlights

The project brings together a playable game, SDL rendering, sprites, and a virtual player in one C application.
