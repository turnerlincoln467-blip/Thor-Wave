Thor Wave
A console-style game launcher for the AYN Thor and other Android handhelds.

Thor Wave turns your handheld into something that feels like a games console instead of a phone. When you turn it on, you get a row of categories across the top of the screen, your games listed underneath, and soft glowing waves moving in the background. You pick a game, press a button, and it opens straight into the right emulator. You never have to dig through Android menus or remember which app plays which system.

It's built for the AYN Thor and makes use of both of its screens, but it works on any Android 8.0 or newer device with a controller or a touchscreen.

What it's for
If you play retro games on an Android handheld, your games are probably spread across a dozen emulators, each with its own menus and its own way of finding games. Thor Wave puts all of them in one place:

One home for every game. Your SNES, GBA, PS1, PS2, GameCube, DS and other games all live in the same menu, sorted for you.
Feels like a console. It fills the whole screen, works entirely with the controller, and can replace the Android home screen. Pressing Home brings you back to your games, not to a page of app icons.
Gets out of the way. Choose a game and it opens in the emulator you've chosen for that system. When you quit the game, you're back in the launcher where you left off.
What it does
Smart folders
Thor Wave doesn't make you organise anything. It reads your library and builds folders automatically, and keeps them up to date as you play:

Category	Folders inside
Games	Recently Played, Favourites, Most Played, Recently Added, Never Played, All Games A–Z, By Decade
Systems	One folder per console you own games for, each shown with a picture of that console
Genres	One folder per genre
Apps	Emulators, Android Games, All Apps, with each app's own icon
Settings	Theme, System, Library and Artwork, each in its own folder
Open a folder and it slides in from the right. Go back and it slides away again.

Finds your games for you
Put your games in a ROMs folder with one folder per system, and Thor Wave finds them on internal storage and on SD cards:

ROMs/
  snes/    Chrono Trigger (USA).sfc
  gba/     Metroid Fusion (USA).gba
  psx/     Final Fantasy VII (USA).m3u
  ps2/     Okami (USA).iso
  gc/      Metroid Prime (USA).rvz
While it scans, it:

Tidies names: Legend of Zelda, The (USA) [!].sfc becomes The Legend of Zelda.
Shows multi-disc games once, using the .m3u playlist when there is one.
Skips the .bin files that belong to a .cue, and ignores save files, text files and other stray files.
Keeps your favourites and play counts when you scan again.
It recognises the usual folder names (nes, snes, n64, gc, wii, gb, gbc, gba, nds, 3ds, psx, ps2, psp, genesis, megadrive, dreamcast, arcade, mame, fbneo, switch and more). If your games are somewhere else, add the folder under Settings › Library › Extra Game Folders.

Starts games in your emulators
Each system has ready-made settings for the emulators people use most:

RetroArch (Play Store and 64-bit versions), with the right core for each system
DuckStation for PS1
NetherSX2 / AetherSX2 for PS2
PPSSPP and PPSSPP Gold for PSP
Dolphin for GameCube and Wii
DraStic and melonDS for DS
Flycast and Redream for Dreamcast
Azahar / Lime3DS / Citra for 3DS
You can change which emulator a system uses in Settings › Library › Emulator Apps. If yours isn't listed, choose Other app… and pick it from your installed apps. If an emulator won't open a game directly, Thor Wave opens the emulator itself so you can still pick the game there.

Uses both screens
On the AYN Thor, the bottom screen becomes a companion display:

A large picture of the selected console, or the game's box art
The game's title, system, genre, year, how many times you've played it and when you last played it
The list you're in, which you can tap to scroll and select
An A–Z bar to jump through long lists of games
Big touch buttons: Back, Up, Down, Options and Start
Category tabs across the top
The two screens always stay in sync. When you start a game, the bottom screen steps aside so dual-screen emulators like DS and 3DS can use it. You can turn it off in Settings › System › Bottom Screen.

Artwork from SteamGridDB
Connect a free SteamGridDB account and Thor Wave downloads box art and background images for your games:

Download Artwork for All Games fills your whole library in one go.
Find Artwork (in a game's options) lets you choose the right match by hand.
When a game is selected, its background image fades in behind the menu.
Every game also has links to Open on SteamGridDB and Look up on SteamDB.
Get your free API key at https://www.steamgriddb.com/profile/preferences/api, then paste it into Settings › Artwork › SteamGridDB Key.

Console pictures
Every system folder shows a picture of its console. Thor Wave comes with drawn pictures that always work, even offline. When it's online, it can also download real studio photos (Settings › Artwork › Real Console Photos). You can use your own photo for any console in Settings › Library › Console Pictures.

Make it yours
Colour: 12 colour presets plus Midnight, a Change every month mode, or any custom colour. The background changes as you move through the list, so you see each colour before picking it.
Wave style: Classic, Calm, Lively or Off.
Particles: floating dots over the waves, on or off.
Animation speed: Fast, Normal or Relaxed.
Sound effects: soft menu sounds, on or off.
Clock: 12-hour or 24-hour.
Confirm button: confirm with the bottom button (A) or the right button (B).
Your library, your way
Favourite any game, and it appears with a star in the Favourites folder.
Edit a game's title, system, genre, year or file.
Add games by hand, or import a whole list at once (Title | System | Genre | Year, one per line).
Delete games you don't want to see.
Everything is saved on the device.
Controls
Controller (AYN Thor built-in controls or any gamepad)
Button	What it does
D-pad / Left stick	Move around. Hold to scroll faster.
A	Open a folder, start a game, choose a setting
B	Go back / close
Y or X	Options for the selected game or folder (favourite, info, artwork, edit, delete)
Start	Options
L1 / R1	Switch category (on the main bar) or jump 8 items up or down (inside a folder)
Select	Jump straight back to the Games category
Left (inside a folder)	Go back out of the folder
Right (on a folder)	Open the folder
Home	Return to the top of the launcher
If you prefer to confirm with the right button, swap A and B in Settings › System › Confirm Button.

Touchscreen
Gesture	What it does
Swipe left / right	Change category
Swipe up / down	Scroll through the list
Tap an item	Select it
Tap the selected item again	Open or start it
Hold an item	Options
‹ at top left	Go back
Bottom screen buttons	Back, Up, Down, Options, Start, and A–Z jumping
Keyboard (browser version)
Key	What it does
Arrow keys	Move
Enter / Space	Open / start
Esc / Backspace	Back
Y	Options
Installing
Download ThorWave.apk and copy it to your device.
Open it and allow installing from that source when Android asks.
On first launch, allow All files access so Thor Wave can find your games.
Put your games in ROMs/<system> folders, then choose Find My Games, or Settings › Library › Scan for Games.
(Optional) Make it your home screen in Settings › System › Use as Home Screen.
(Optional) Add your SteamGridDB key for box art.
Needs Android 8.0 or newer. The emulators themselves are separate apps that you install yourself.

Building from source
There's no Gradle setup. The APK is built straight from the Android SDK tools:

./build-apk.sh
This needs the Android SDK (platform 34 and build-tools 35) and a JDK. The script copies index.html into the app, compiles the Java code, and outputs a signed ThorWave.apk. Keep thorwave.keystore safe: updates have to be signed with the same key to install over an existing copy.

The whole interface is a single index.html. You can also open it in a desktop browser to try the menus, with a sample library and a preview of both Thor screens.

Credits
Console photos by Evan-Amos, Wikimedia Commons. Public domain, except the SNES and Dreamcast photos, which are CC BY-SA 3.0.
Game artwork is provided by SteamGridDB and its community.
Thor Wave isn't affiliated with AYN, Sony, Nintendo, Sega, SteamGridDB or SteamDB. All trademarks belong to their owners.
Thor Wave doesn't include any games or BIOS files. Only play games you own.
