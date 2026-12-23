# Anvil

**A map editor for Garry's Mod that stands on its own: draw, texture, light and publish, without Hammer.**
*[Version française plus bas](#français)*

> **Preview.** Expect bugs, and keep copies of your maps.

## What it does

- Solids and meshes in one window: draw, carve, hollow, move points, edges and faces, one 3D view and three flat ones
- Terrain: sculpt, erosion, heightmaps, grounds that blend, trees and rocks sown on it
- Roads, rivers, walls, buildings with their rooms and stairs, that can be changed at any time
- Prefabs: change the original, every copy follows
- Imports `.glb`, `.gltf`, `.fbx` and `.obj` models, and physically based materials
- Opens `.anvil`, `.vmf`, `.uwm` and, as an experiment, `.bsp`
- Lets AI agents work in the open window (MCP)

## Install

1. Download `Anvil-0.1.0-win-x64.zip` from the [Releases](https://github.com/Fozkais/Anvil-Editor/releases) and extract it anywhere.
2. Open `Anvil.exe`. `F1` lists the keys.

**You need** 64-bit Windows 10 or 11 and Garry's Mod from Steam, which gives the models and the textures. Windows may say "unknown publisher": *More info*, then *Run anyway*. Only download it from here.

**To play your maps** you need [Gmod: Unbound](https://github.com/Fozkais/Gmod-Unbound): published maps use its format, and do not work in the original game.

## With an AI agent

With Claude Code:

    claude mcp add anvil -- "C:\path\to\Anvil\Anvil.exe" mcp

Other clients: command `Anvil.exe`, argument `mcp`, over standard input and output. The agent works on your open map, with the same undo. It is told to work with prefabs, levels of detail and a low cost, and has a `review` tool that says what to make lighter. Save your map first.

## Known limits

- The live link with the game is not reliable yet: publish the map to play it.
- No export to a regular `.bsp` map.
- Imported `.bsp` maps are not complete (stairs, doors, water).

Problems and ideas: [issues](https://github.com/Fozkais/Anvil-Editor/issues). The libraries used are listed in `licenses.txt`, in the download. Independent project, not affiliated with Facepunch Studios or Valve.

---

## Français

**Un éditeur de maps autonome pour Garry's Mod : dessiner, texturer, éclairer et publier, sans Hammer.**

> **Préversion.** Attendez-vous à des bugs et gardez des copies de vos maps.

- **Installer :** téléchargez `Anvil-0.1.0-win-x64.zip` dans les [Releases](https://github.com/Fozkais/Anvil-Editor/releases), extrayez-le où vous voulez et ouvrez `Anvil.exe`. `F1` liste les raccourcis. Le français est dans *Help > Language*.
- **Il faut** Windows 10 ou 11 en 64 bits et Garry's Mod sur Steam, qui fournit les modèles et les textures. Si Windows affiche « éditeur inconnu » : *Informations complémentaires*, puis *Exécuter quand même*.
- **Pour jouer vos maps**, il faut [Gmod: Unbound](https://github.com/Fozkais/Gmod-Unbound). Elles ne marchent pas dans le jeu d'origine.
- **Agents IA :** `claude mcp add anvil -- "C:\chemin\vers\Anvil\Anvil.exe" mcp`. L'agent travaille sur la map ouverte, avec la même annulation. Enregistrez d'abord.
- **Limites :** le lien en direct avec le jeu n'est pas encore fiable, il n'y a pas d'export en `.bsp` classique, et l'import de `.bsp` est incomplet.
