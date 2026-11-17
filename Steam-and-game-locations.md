# Steam and game locations

Good news first: most of the time you don't have to do anything. r2modmac looks for Steam and your games on its own. This page is for the times it can't, or when you want to set things up yourself.

The screens changed a little between versions, so pick yours:

- [Version 1.1.0 and earlier](#version-110-and-earlier)
- [Newer versions](#newer-versions)

---

## Version 1.1.0 and earlier

Everything lives in one place: **Profile Settings** (the gear next to your profile).

![Profile Settings in version 1.1.0](images/old-profile-settings.png)

### Steam Directory

This is the folder of the Steam you use. r2modmac finds the usual ones by itself, so you can leave it alone unless your Steam is somewhere unusual.

- **macOS, normal Steam app:** `~/Library/Application Support/Steam`
- **macOS, Steam inside a bottle (CrossOver, Whisky and similar):** the `Steam` folder inside the bottle, under `drive_c/Program Files (x86)`
- **Windows:** `C:\Program Files (x86)\Steam`

Press **Browse**, pick the folder, then **Save**.

> Tip on macOS: in the folder picker, press ⌘⇧G to type a path.

### Game Directory

This shows where the current game was found. If it's green and has a path, you're done.

If the game isn't found, press **Manually Locate Game Folder** and choose the game's own folder. It's the same thing you do for games that don't come from Steam.

### Games on another drive

The game is found as long as Steam lists that library. If it isn't found, choose the game's folder by hand with the button above.

### Not using Steam?

Epic Games, GOG or a copy from somewhere else works too. Open **Profile Settings** and choose the game's own folder under **Game Directory**.

---

## Newer versions

The Steam folder moved out of Profile Settings and into **Preferences → Game locations**, where it's grouped with your game libraries. Profile Settings keeps **Game Directory**, with a **Steam locations** button on the same line that jumps straight to the new section.

![Profile Settings with the Steam locations button](images/profile-settings-steam-locations.png)

### macOS

You can have more than one kind of Steam on a Mac, and r2modmac looks for all of them.

**Steam for macOS** is the normal Steam app. If you've installed [NotProton](https://github.com/NotProtonNot/NotProton), its version is shown right under the name. NotProton lets Windows-only games run from this same Steam, and r2modmac knows how to launch them that way.

**Steam for Wine** is a Windows Steam running inside a bottle (CrossOver, Whisky and similar). It's found automatically too. You only need to pick it yourself if your bottle lives somewhere unusual: choose the `Steam` folder inside the bottle, the one under `drive_c/Program Files (x86)`.

![Game locations in Preferences](images/game-locations.png)

Each one shows **Found** or **Not found**. If something says *Not found* but you know it's installed, press **Choose…** and point to its folder. **Auto** takes you back to automatic detection.

> Tip: in the folder picker, press ⌘⇧G to type a path, handy for `~/Library/Application Support/Steam`.

### Windows

You'll see a single **Steam for Windows** row. It's normally found on its own. If Steam is installed somewhere unusual, press **Choose…** and select the folder that contains `steam.exe`.

### Linux

You'll see a single **Steam** row. r2modmac checks the usual places for you: the regular install, the `~/.steam` links, and the Flatpak and Snap versions. If yours is elsewhere, press **Choose…**.

### Games on other drives

Games installed on an external drive or a second disk are found as long as Steam knows about that library. Open **Libraries** to see them all:

- the number next to the name is how many games each library holds
- a library that says **Disconnected** is on a drive that isn't plugged in right now
- **Add folder…** lets you add a library Steam doesn't list. Pick the folder that contains `steamapps` (for example `SteamLibrary` on your drive). Libraries you add yourself have a **×** to remove them again

![The Libraries list, with a drive that is not connected](images/game-locations-libraries.png)

If a game suddenly isn't found, check that the drive is connected and that its library isn't marked *Disconnected*.

### Not using Steam?

Epic Games, GOG or a copy from somewhere else works too. Open **Profile Settings**, and under **Game Directory** choose the game's own folder. That's all r2modmac needs.

### Quick fixes

| What you see | Try this |
| --- | --- |
| "Game not found in your Steam libraries" | Open **Steam locations**, check the Libraries list, or choose the game folder by hand |
| A library says *Disconnected* | Plug the drive back in |
| Steam says *Not found* but it's installed | **Choose…** and pick its folder |
| You picked the wrong folder | **Auto** goes back to automatic detection |
