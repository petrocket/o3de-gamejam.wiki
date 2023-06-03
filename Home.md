The `o3de-gamejam` repository contains ready-to-use game project for the latest O3DE SDK which includes:
1. Pre-built project binaries - no building/compiling code required.
2. Script for creating a release build that you can give to someone else to play your game.
3. PopcornFX for creating particle FX and Wwise for audio

### Cons
1. If you want to write c++ or add new Gems that require compiling, you'll need to compile everything so the pre-built stuff is useless to you.
2. If there is stuff in this project you don't need, you may not be able to easily remove it without re-compiling.


## How the project was created
1. Install the O3DE SDK and clone the engine source code from GitHub
2. Create a project from the SDK with most every Gem enabled (don't compile it yet)
3. Download the PopcornFX gem into the project`s Gem folder and register in the `project.json` or `gem.json`
4. Copy the AudioEngineWwise gem into the project`s Gem folder and register in the `project.json` or `gem.json`
5. Compile the `profile` build of the project and copy it into a `bin` folder in the project
6. Compile the `release` monolithic build of the project (from the source engine) and copyt it into a `bin` folder in the project
7. Setup PopcornFX
    1. Fix the asset paths by copying PopcornFX passes and shaders into the project folder
    2. If you put PopcornFX or any Gem inside the project folder the asset paths will be messed up, one way to fix the problem is to update your `assetprocessor_settings.setreg` to add `Exclude <path>` entries so the AssetProcessor won't copy all the files into the Cache with the wrong path.   You also need to copy the assets out of Gems and put them in the project folder until there is a way to remap a folder path, which would be much easier.
8. Setup Wwise
    1. Create or copy an existing Wwise project and audio banks into `Sounds/wwise_project` and `Sounds/wwise`
    2. Create or copy an existing `libs/gameaudio/wwise/default_controls.xml` and `game_controls.xml`  - these might be generated for you when you export your sounds banks in the Wwise Editor.
9. Create a default empty level
10. Create/update the `Registry/game.setreg` to launch that game level on startup and set default graphics settings, maybe a splash screen?
11. Create initial `AssetBundling/SeedLists/GameSeedList.seed` using the AssetBundler.exe that includes the game that you created, the audio banks and the PopcornFX assets.
12. Create a release script that does the following:
    1. process all project and engine assets with the AssetProcessorBatch.exe
    2. update the seedlist with all assets in the project folder and create .pak files using AssetBundlerBatch.exe
    3. copy the release game launcher (and a couple .dlls) and .pak files into the export folder
13. Celebrate!
