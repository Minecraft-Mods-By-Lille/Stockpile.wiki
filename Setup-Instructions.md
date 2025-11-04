# Setup Instructions

This guide will help you set up the Stockpile mod development environment.

## Prerequisites

Before you begin, make sure you have:
- ✅ **Java 21** or newer installed ([Download here](https://adoptium.net/))
- ✅ **VS Code** (recommended) or another IDE
- ✅ **Git** for version control

**Verify Java installation:**
```bash
java -version
```
You should see Java version 21 or higher.

---

## Step 1: Clone the Repository

```bash
git clone https://github.com/Minecraft-Mods-By-Lille/Stockpile.git
cd Stockpile
```

## Step 2: Understanding the Project

The Stockpile mod uses:
- **Minecraft**: 1.21.1
- **NeoForge**: 21.1.57
- **Gradle**: 8.8 (via wrapper)
- **Java**: 21

All configuration is in `gradle.properties`:
```properties
mod_id=stockpile
mod_name=Stockpile
mod_version=1.0.0
mod_description=A Minecraft mod inspired by Silent Gear...
mod_authors=Lille
```

## Step 3: First Build

Run the Gradle build to download dependencies:
```bash
./gradlew build
```

This will:
- Download NeoForge and Minecraft
- Set up the development environment
- Compile the mod
- Create a JAR file in `build/libs/`

**Note**: The first build takes 5-15 minutes as it downloads everything.

## Step 4: Run the Mod in VS Code

The project includes pre-configured launch configurations:

1. Open the Stockpile folder in VS Code
2. Go to Run and Debug (Ctrl+Shift+D)
3. Select a configuration:
   - **Client** - Run Minecraft client with the mod
   - **Server** - Run dedicated server
   - **Data** - Generate data files
   - **GameTestServer** - Run automated tests
4. Press F5 to start

**First run takes time** as Minecraft downloads assets and sets up the environment.

## Step 5: Project Structure

```
Stockpile/
├── src/main/
│   ├── java/com/yourname/stockpile/
│   │   ├── Stockpile.java           (Main mod class)
│   │   ├── item/                    (Items and creative tabs)
│   │   └── util/                    (Tool tiers)
│   └── resources/
│       ├── assets/stockpile/        (Client-side: models, textures, lang)
│       └── data/stockpile/          (Server-side: recipes, loot, advancements)
├── build.gradle                     (Build configuration)
├── gradle.properties                (Mod properties)
└── settings.gradle                  (Project settings)
```

## Step 6: Making Changes

### Adding a New Tool
1. Register item in `ModItems.java`
2. Create model JSON in `assets/stockpile/models/item/`
3. Add texture PNG in `assets/stockpile/textures/item/`
4. Add translation in `assets/stockpile/lang/en_us.json`
5. Create recipe in `data/stockpile/recipe/`

### Testing Changes
- Use VS Code debugger (F5) to test in-game
- Set breakpoints in code for debugging
- Check logs in the Debug Console

## Step 7: Building for Release

Clean build and create distributable JAR:
```bash
./gradlew clean build
```

The mod JAR will be in `build/libs/stockpile-1.0.0.jar`

## Common Issues

### Build fails with "Could not find mod_id"
→ Make sure `gradle.properties` has all required properties

### VS Code debugger won't start
→ Run `./gradlew build` first to generate required files  
→ Make sure Java 21 is installed and configured

### Missing textures/models in-game
→ Check that file names match exactly (case-sensitive)  
→ Verify paths in model JSON files

### Changes not showing in-game
→ Stop the game completely and rebuild with `./gradlew build`  
→ Clear the `build/` folder and rebuild

## Additional Resources

- [NeoForge Documentation](https://docs.neoforged.net/)
- [Minecraft Wiki](https://minecraft.wiki/)
- [NeoForge Discord](https://discord.neoforged.net/)
- [ModDevGradle Wiki](https://github.com/neoforged/ModDevGradle/wiki)

## Need Help?

Check the [File Structure](File-Structure) page for detailed codebase organization, or open an issue on GitHub!
