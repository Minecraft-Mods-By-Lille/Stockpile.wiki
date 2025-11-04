# Loot Tables and Advancements Implementation Summary

## Overview
This document summarizes the loot table system and advancement system implemented for the Stockpile mod, inspired by AllTheModium's structure.

## Loot Tables Implemented

### Tier Distribution Strategy
- **Tier 0 (Toy) & Tier 1 (Bone)**: Village chests (common, early game)
- **Tier 2 (Hardened Clay, Crystal Glass) & Tier 3 (Copper)**: Overworld dungeons and strongholds (mid-game)
- **Tier 4 (Obsidian Alloy, Adamantine)**: Nether fortresses and End cities (late game)
- **Tier 5 (Voidsteel, Starlight Steel) & Tier 6 (Dragonsteel)**: NOT LOOTABLE (craft-only, endgame progression)

### Loot Table Files Created

#### 1. **Village Toolsmith Chests**
- Contains: Toy and Bone tier tools (swords, axes, pickaxes, shovels, hoes)
- Rolls: 1-3 items per chest
- Weights: Toy tools more common (8-10), Bone tools less common (4-6)

#### 2. **Village Weaponsmith Chests**
- Contains: Toy and Bone weapons (swords, spears) + vanilla bones
- Rolls: 1-2 items per chest
- Weights: Toy weapons (10-12), Bone weapons (7-8), Bones (15)

#### 3. **Simple Dungeon Chests**
- Contains: Hardened Clay and Crystal Glass tools + crafting materials
- Rolls: 1-4 items per chest
- Weights: Hardened Clay (6-8), Crystal Glass (4-6), Materials (10-12)
- Materials: Clay balls (8-16), Glass blocks (4-12)

#### 4. **Stronghold Library Chests**
- Contains: Copper and Crystal Glass tools + copper ingots
- Rolls: 2-5 items per chest
- Weights: Copper tools (7-10), Crystal Glass tools (6-7), Copper ingots (15, quantity 4-12)

#### 5. **Nether Bridge Chests**
- Contains: Obsidian Alloy tools + ingots and obsidian
- Rolls: 1-3 items per chest
- Weights: Tools (5-8), Obsidian Alloy Ingots (10, quantity 1-3), Obsidian blocks (12, quantity 4-8)

#### 6. **End City Treasure Chests**
- Contains: Adamantine tools (including rare Paxel) + ingots
- Rolls: 2-4 items per chest
- Weights: Tools (5-9), Paxel (3 - very rare!), Adamantine Ingots (12, quantity 2-5), Obsidian Alloy Ingots (8, quantity 1-3)

## Advancements Implemented

### Material Advancements (5 total)

1. **"Hellish Alloy"** - Obsidian Alloy Ingot
   - Frame: Task (normal difficulty)
   - Trigger: Obtain Obsidian Alloy Ingot

2. **"Unbreakable Metal"** - Adamantine Ingot
   - Frame: Task
   - Trigger: Obtain Adamantine Ingot

3. **"Forged from the Void"** - Voidsteel Ingot
   - Frame: Goal (harder difficulty, purple color)
   - Trigger: Obtain Voidsteel Ingot

4. **"Stellar Craftsmanship"** - Starlight Steel Ingot
   - Frame: Goal
   - Trigger: Obtain Starlight Steel Ingot

5. **"Dragonforged"** - Dragonsteel Ingot
   - Frame: Challenge (hardest difficulty, special icon)
   - Trigger: Obtain Dragonsteel Ingot

### Tool Crafting Advancements (5 examples)

1. **"Mining the Nether"** - Craft Obsidian Alloy Pickaxe
   - Parent: "Hellish Alloy" advancement
   - Trigger: Craft Obsidian Alloy Pickaxe

2. **"Endgame Warrior"** - Craft Adamantine Sword
   - Parent: "Unbreakable Metal" advancement
   - Trigger: Craft Adamantine Sword

3. **"Void Excavator"** - Craft Voidsteel Pickaxe
   - Parent: "Forged from the Void" advancement
   - Frame: Goal
   - Trigger: Craft Voidsteel Pickaxe

4. **"Starborne Blade"** - Craft Starlight Steel Sword
   - Parent: "Stellar Craftsmanship" advancement
   - Frame: Goal
   - Trigger: Craft Starlight Steel Sword

5. **"Ultimate Multitool"** - Craft Dragonsteel Paxel
   - Parent: "Dragonforged" advancement
   - Frame: Challenge
   - Trigger: Craft Dragonsteel Paxel

## Language File Updates

Added 15 new translation entries for advancement titles and descriptions:
- 5 material ingot advancements (titles and descriptions)
- 5 tool crafting advancements (titles and descriptions)
- All advancements display properly in English (en_us)

## Advancement Progression Chain

The advancement system creates a logical progression:
```
Minecraft Story Root
  ├─> "Hellish Alloy" (Obsidian Alloy Ingot)
  │   └─> "Mining the Nether" (Craft Obsidian Alloy Pickaxe)
  ├─> "Unbreakable Metal" (Adamantine Ingot)
  │   └─> "Endgame Warrior" (Craft Adamantine Sword)
  ├─> "Forged from the Void" (Voidsteel Ingot) [GOAL]
  │   └─> "Void Excavator" (Craft Voidsteel Pickaxe)
  ├─> "Stellar Craftsmanship" (Starlight Steel Ingot) [GOAL]
  │   └─> "Starborne Blade" (Craft Starlight Steel Sword)
  └─> "Dragonforged" (Dragonsteel Ingot) [CHALLENGE]
      └─> "Ultimate Multitool" (Craft Dragonsteel Paxel)
```

## Weight System Explanation

Weights control how likely an item is to appear in a chest:
- **Higher weight = More common** (e.g., basic materials: 12-15)
- **Medium weight = Uncommon** (e.g., lower tier tools: 6-8)
- **Lower weight = Rare** (e.g., higher tier tools: 3-5)
- **Very low weight = Very rare** (e.g., Adamantine Paxel: 3)

## How to Add More

### To add a new loot table:
1. Create a new JSON file in the mod's loot table directory
2. Define pools with rolls, entries, and weights
3. The loot table will automatically inject into the corresponding vanilla chest type

### To add more tool advancements:
1. Create a new advancement JSON file
2. Set the parent to the appropriate material ingot advancement
3. Add translations for the title and description
4. Use appropriate frame types:
   - **Task**: Normal difficulty (brown icon)
   - **Goal**: Important milestone (purple icon)
   - **Challenge**: Ultimate achievement (gold icon with special border)

## Testing Recommendations

1. **Build the mod**: Compile using Gradle
2. **Start development environment**: Launch the client
3. **Test loot tables**:
   - Locate villages to find toolsmith and weaponsmith chests
   - Find stronghold libraries for mid-tier tools
   - Explore nether fortresses for Obsidian Alloy tools
   - Discover end cities for Adamantine tools
   - Open chests and check for Stockpile items
4. **Test advancements**:
   - Obtain material ingots through crafting or commands
   - Check if advancement unlocks (top-right notification)
   - Press 'L' key to open advancement menu
   - Craft tools and verify tool advancements unlock

## Notes

- Loot tables will NOT work in already-generated chunks; you need to explore new areas or create a new world
- Advancement triggers are "inventory_changed", meaning they activate as soon as you pick up the item
- The parent chain ensures players must get the ingot before the tool advancement shows up
- Frame types (task/goal/challenge) affect the icon appearance and should match difficulty
