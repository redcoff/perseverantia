# perseverantia

A 3D tower defence game about keeping your sanity. Nightmares walk towards you, and you hold them back with light: small lamps, lamps and obelisks. Happiness is the currency for building towers. If your sanity runs out, your mind is "filled by endless darkness".

Made in Unity in summer 2022 for a game development course.

## Features

- A tutorial and three levels, each played in rounds with a break for building in between
- Three towers with different attacks, prices and ranges
- Enemies get tougher every round
- Final score based on rounds survived and happiness left
- Custom Unity editor window for setting the number of enemies per round (`Window > EnemyLevel`)

## Running

1. Clone the repository and open the inner `perseverantia` folder in Unity 2021.3 LTS (made with 2021.3.6f1). The first import takes a few minutes.
2. Open `Assets/Scenes/MainMenu.unity` and press Play.

Pick a tower in the bottom panel, click a tile to build it, then start the round. Escape pauses the game.

## Code

Scripts are in `perseverantia/Assets/Scripts`: `Game` (level flow), `Spawning` (enemy waves), `Tower`, `Enemy`, `Player` (happiness and sanity), `Map` and `UI` (UI Toolkit).

## Third-party assets

- [Tower Defense assets](https://www.kenney.nl) by Kenney (CC0)
- [DOTween](http://dotween.demigiant.com) by Demigiant
- AlpaSun Fade
- Major Mono Display font (OFL)
- Menu music: "calm and sad" by tyops, Freesound
