# Simple Rice Equipment (FS25)

**Author:** JM Mods  
**Game:** Farming Simulator 25  
**Version:** 1.0.0.0  

## Overview
A lightweight, strictly XML-based modification for Farming Simulator 25. This mod allows standard rice to be planted and harvested using standard base-game and modded equipment, completely bypassing the need for specialized sapling planters and dedicated rice harvesters. 

Designed with a "nothing else" philosophy: it introduces zero additional scripts, zero background mechanics, and no unwanted gameplay bloat. It simply appends standard rice to the native equipment categories.

## Features
* **Expanded Planting:** Adds standard rice to the `sowingMachine` and `planter` categories, enabling compatibility with regular seeders and precision planters.
* **Simplified Harvesting:** Adds standard rice to the `grainHeader` and `combine` categories, allowing normal combines to harvest and hold the crop.
* **Performance Friendly:** Uses native XML appending (`fruitTypes.xml` and `fillTypes.xml`) instead of Lua scripts, ensuring absolute maximum compatibility and zero performance overhead.
* **Multi-language Support:** Includes native localization for English, French, and German.

## Installation
1. Download the latest release `.zip` file from the repository.
2. Do not extract the contents.
3. Move the downloaded `.zip` file into your Farming Simulator 25 mods folder:
   * **Windows:** `Documents\My Games\FarmingSimulator2025\mods`
4. Launch the game and ensure "Simple Rice Equipment" is checked in your mod list before loading your savegame.

## Mod Conflict Notes
Because this mod utilizes standard base-game XML category appending rather than overwriting the entire fruit or fill type files, it should be highly compatible with nearly all maps and other equipment mods. Any custom seeder or combine that utilizes standard base-game categories will automatically inherit the ability to handle rice.