<div align="center">

<a href="https://ko-fi.com/gerrykeys"><img src="https://ko-fi.com/img/githubbutton_sm.svg" alt="Buy me a coffee on Ko-fi" height="36"></a>

**Enjoying Retro Play? Buy me a coffee!**<br>
If it brought back a game from your childhood, or saved you an evening of fixing gamelists,<br>
a coffee on [Ko-fi](https://ko-fi.com/gerrykeys) is the nicest thanks. Every coffee turns into new features,<br>
more systems and frontends, and fewer bugs. ☕

<br>

<img src="images/library.webp" alt="Retro Play Game Manager: the library, with Continue playing on top and the systems in the sidebar" width="100%">

<br><br>

<img src="images/icon.png" alt="" width="96">

# Retro Play Game Manager

**Your retro games, tidy and ready to play.**

[**Website & guide**](https://retroplay-gamemanager.com/) &nbsp;·&nbsp;
[**Download**](https://github.com/gerrykeys/retro-play-game-manager/releases/latest)

</div>

<br>

Retro Play Game Manager keeps your games in order: you add them, fix titles and covers, and install them with one click on the frontend you play on.

## Supported frontends

<table>
  <tr>
    <td align="center" valign="top" width="20%">
      <a href="https://retroplay-gamemanager.com/guide/es-de/"><img src="images/frontends/es-de.png" width="64" height="64" alt="ES-DE"></a><br>
      <b>ES-DE</b><br>
      <sub>On your PC</sub>
    </td>
    <td align="center" valign="top" width="20%">
      <a href="https://retroplay-gamemanager.com/guide/mister-fpga/"><img src="images/frontends/mister.png" width="64" height="64" alt="MiSTer FPGA"></a><br>
      <b>MiSTer FPGA</b><br>
      <sub>On your network, or its SD card</sub>
    </td>
    <td align="center" valign="top" width="20%">
      <a href="https://retroplay-gamemanager.com/guide/retroarch/"><img src="images/frontends/retroarch.png" width="64" height="64" alt="RetroArch"></a><br>
      <b>RetroArch</b><br>
      <sub>On your PC or an Android device, with its playlists</sub>
    </td>
    <td align="center" valign="top" width="20%">
      <a href="https://retroplay-gamemanager.com/guide/retropie/"><img src="images/frontends/retropie.png" width="64" height="64" alt="RetroPie"></a><br>
      <b>RetroPie</b><br>
      <sub>A Raspberry Pi on your network</sub>
    </td>
    <td align="center" valign="top" width="20%">
      <a href="https://retroplay-gamemanager.com/guide/batocera/"><img src="images/frontends/batocera.png" width="64" height="64" alt="Batocera"></a><br>
      <b>Batocera</b><br>
      <sub>PC, Raspberry Pi or handheld on your network</sub>
    </td>
  </tr>
</table>

<p align="center">
  <img src="images/timeline.webp" alt="The timeline: the systems and their games, year by year" width="100%">
</p>

## How it works

| | |
|---|---|
| 🗄️ **The archive** | The folder with your games and everything that describes them: titles, covers, videos, saves. On your PC, a drive or a NAS. |
| 🖥️ **The app** | Shows the archive like a game store. Here you search, fix and complete: every change goes into the archive. |
| 🎮 **The frontend** | Where you play: <img src="images/frontends/es-de.png" width="20" height="20" align="top" alt=""> **ES-DE** or <img src="images/frontends/retroarch.png" width="20" height="20" align="top" alt=""> **RetroArch** on your PC, **RetroArch** on an Android device, a <img src="images/frontends/mister.png" width="20" height="20" align="top" alt=""> **MiSTer FPGA**, a <img src="images/frontends/retropie.png" width="20" height="20" align="top" alt=""> **RetroPie** or a <img src="images/frontends/batocera.png" width="20" height="20" align="top" alt=""> **Batocera**. The app installs games there and starts them. |

> [!TIP]
> **Scrape your games with ScreenScraper.** Much of the app comes alive only when your games have their details and media: the timeline and *On this day* need the release dates, the company map the developers, the game page, Retro TV, Arcade Room and Under the Covers the videos, the Game Shelf and the Game Desk the covers. Right after adding games, get them from [ScreenScraper](https://www.screenscraper.fr/): a free account is enough. → [How to scrape](https://retroplay-gamemanager.com/guide/scraping/)

## Download

Get the latest version from the [**Releases**](https://github.com/gerrykeys/retro-play-game-manager/releases/latest) page. It runs on **Windows 10 and 11 (64-bit)**.

| File | |
|---|---|
| `Retro-Play-Game-Manager-Setup-<version>.exe` | **Recommended.** Installs the app; it then updates itself. |
| `Retro-Play-Game-Manager-<version>-portable.exe` | No installation, runs from any folder. It updates itself too. |

What each version brought: the [**release notes**](https://retroplay-gamemanager.com/guide/release-notes/).

### Requirements

| | |
|---|---|
| **System** | Windows 10 or 11, 64-bit |
| **Memory** | 8 GB of RAM. With a 3D scene open the app holds about 2 GB, up to 3.4 GB on integrated graphics. |
| **Disk** | About 407 MB installed, plus your archive. |
| **Graphics** | DirectX 11. For the 3D scenes, a dedicated graphics card: on a small integrated chip the library and most scenes run, but the Game Shelf may not draw at all (on the chip tried its bookcase stays white), Retro TV is slower (slower still with the Beam and Phosphor shaders), the Game Desk slows down once a game is in its console, Arcade Room stutters for a while after you open it or take a token, and while a token is close up, the Trophy Room is slower while a cup fills, turns or makes way for another, and the game page across the whole window scrolls more slowly (in **Settings → Appearance** you can have the page as before). |

Measured on one PC, the game page across the whole window with version 1.8.0: an NVIDIA RTX 5080 keeps every scene at 240 frames per second, with any shader, and the game page at 240 (about 225 while it scrolls); the Ryzen 7 9800X3D's built-in Radeon (2 compute units) runs the game page at about 233 with its video playing but scrolls it at about 60–75 (the page as before, about 150–185), doesn't draw the Game Shelf (1.6.0 and 1.7.0 neither), runs the Trophy Room at about 15–20 while a cup fills, turns or makes way for another, Under the Covers at the screen's rate with the light on or off, the Game Desk's boxes at about 175 and, with a game in its console, at about 35 (27 with Beam, 47 with Phosphor), Retro TV at about 75 (60 with Beam, 65 with Phosphor), and Arcade Room at the screen's rate once it settles, after stutters down to about 5 when you take a token and for as long as a token is close up. Never tried on mid-range or older graphics cards, nor with less memory: the 8 GB is a suggestion, not a measurement.

> [!NOTE]
> The app is not code-signed yet, so Windows SmartScreen may warn you the first time: click **More info → Run anyway**.

## Features

<table>
  <tr>
    <td width="50%"><img src="images/game-page.webp" alt="Super Metroid’s page across the whole window: its artwork under the frosted title bar and sidebar, the logo, Play and the box"></td>
    <td width="50%"><img src="images/game-page-box.webp" alt="Super Metroid’s page: the box, its back, the cartridge and the manual on a glass shelf"></td>
  </tr>
  <tr>
    <td align="center"><sub>The game page, across the whole window</sub></td>
    <td align="center"><sub>…with the box and its artwork on a glass shelf</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="images/stick.webp" alt="Export games to a stick for Batocera: 3 games with their details and media, the room on the stick and how to use it on Batocera"></td>
    <td width="50%"><img src="images/gog-offline.webp" alt="GOG: the offline installers kept in the archive, Beneath a Steel Sky, Flight of the Amazon Queen, Little Big Adventure and Teenagent"></td>
  </tr>
  <tr>
    <td align="center"><sub>Your games on a stick for Batocera, RetroPie or MiSTer FPGA</sub></td>
    <td align="center"><sub>GOG’s offline installers in the archive</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="images/default-covers.webp" alt="The library: Ecco, Kid Icarus and Lemmings without a cover of their own, each with a default cover in the style of its system’s boxes"></td>
    <td width="50%"><img src="images/phone-3d.webp" alt="The phone: an issue of 16-Bit Gazette in 3D, its cover bending under the finger as the page turns"></td>
  </tr>
  <tr>
    <td align="center"><sub>Default covers for the games that have none</sub></td>
    <td align="center"><sub>The magazines in 3D on the phone</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="images/collections.webp" alt="Collections: Arcade evenings, Platform legends and To finish this winter as banners, each with its two lines and its games’ covers"></td>
    <td width="50%"><img src="images/collection-open.webp" alt="The collection Platform legends opened: its picture, its two lines and its games"></td>
  </tr>
  <tr>
    <td align="center"><sub>Collections, in a showcase of their own</sub></td>
    <td align="center"><sub>…each with two lines and a picture</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="images/export-import.webp" alt="Export / Import: a metadata .zip about to be imported into 36 games, Update or Fill in"></td>
    <td width="50%"><img src="images/shelf-close.webp" alt="Game Shelf: the spines of the Super Nintendo boxes right up close, sharp"></td>
  </tr>
  <tr>
    <td align="center"><sub>Export / Import metadata, collections and magazines</sub></td>
    <td align="center"><sub>The Game Shelf up close</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="images/trophy-room.webp" alt="Trophy Room: Mega Man 2's crystal cup half full of gold, its box beside it"></td>
    <td width="50%"><img src="images/covers-close.webp" alt="Under the Covers: the Advance Wars cartridge close up, taken from its box, to turn all the way round"></td>
  </tr>
  <tr>
    <td align="center"><sub>Trophy Room: a crystal cup for every game you play</sub></td>
    <td align="center"><sub>Under the Covers, up close</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="images/retroarch-android.webp" alt="Connect a frontend: RetroArch on an Android device, its IP address and port for Wireless debugging"></td>
    <td width="50%"><img src="images/free-space.webp" alt="Install 3 games in ES-DE: the bar of the disk after the install, what is used, what this install adds and what stays free"></td>
  </tr>
  <tr>
    <td align="center"><sub>RetroArch on an Android device</sub></td>
    <td align="center"><sub>The free space of the frontend, at a glance</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="images/token-close.webp" alt="Arcade Room: a Street Fighter II token close up in the middle of the hall, turned by a drag, the jar and the cabinet behind it"></td>
    <td width="50%"><img src="images/covers-dark.webp" alt="Under the Covers with the light off: Tetris on a Game Boy, its screen lighting the blanket around it"></td>
  </tr>
  <tr>
    <td align="center"><sub>A token close up, to turn in your hand</sub></td>
    <td align="center"><sub>Under the Covers in the dark</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="images/game-desk-groups.webp" alt="Game Desk: the pointer on the letter S at the foot of the SNES boxes, its games split into the groups St and Su, Street Fighter II Turbo in the first"></td>
    <td width="50%"><img src="images/game-desk-shaders.webp" alt="Game Desk: Street Fighter II Turbo on the SNES monitor, the Picture panel open with the Phosphor shader chosen"></td>
  </tr>
  <tr>
    <td align="center"><sub>Find a game at the Game Desk, as in a telephone book</sub></td>
    <td align="center"><sub>…and see it with Retro TV's shaders</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="images/lived-read.webp" alt="Retro TV: the magazine picked up beside the set, a page being turned by hand"></td>
    <td width="50%"><img src="images/forgiving-search.webp" alt="The search: “castelvania” finds no games, and Did you mean offers Castlevania"></td>
  </tr>
  <tr>
    <td align="center"><sub>Read in hand, as in the Newsstand</sub></td>
    <td align="center"><sub>A search that forgives typos</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="images/crt-beam.webp" alt="Retro TV: the Picture panel with the Beam shader chosen, a Sony Trinitron close up"></td>
    <td width="50%"><img src="images/crt-phosphor.webp" alt="Arcade Room: Donkey Kong on the candy cabinet with the Phosphor shader, the Picture panel open"></td>
  </tr>
  <tr>
    <td align="center"><sub>Three CRT shaders: Beam</sub></td>
    <td align="center"><sub>…and Phosphor, made for OLED screens</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="images/lived-room.webp" alt="Retro TV: beside the set, the open box of Super Metroid with its cartridge and manual, and a magazine with a cassette on it"></td>
    <td width="50%"><img src="images/lived-room-magazine.webp" alt="Retro TV: the magazine taken from beside the set, open at the review of Super Mario Bros. 3"></td>
  </tr>
  <tr>
    <td align="center"><sub>The lived-in room</sub></td>
    <td align="center"><sub>Pick up what you left about</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="images/rooms-weather.webp" alt="Retro TV: a Philco Predicta in a mountain cabin at night, snow falling outside the window"></td>
    <td width="50%"><img src="images/game-desk-room.webp" alt="Game Desk: the Super Nintendo in a city loft at night, rain on the window"></td>
  </tr>
  <tr>
    <td align="center"><sub>Rooms and weather</sub></td>
    <td align="center"><sub>The Game Desk by the window</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="images/under-the-covers.webp" alt="Under the Covers: Advance Wars in a Game Boy Advance in 3D, on the pillow under the covers"></td>
    <td width="50%"><img src="images/newsstand.webp" alt="Newsstand: a magazine open on a lacquered desk, a page pulled by its corner"></td>
  </tr>
  <tr>
    <td align="center"><sub>Under the Covers in 3D</sub></td>
    <td align="center"><sub>The Newsstand in 3D</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="images/driving-cabinet.webp" alt="Arcade Room: the driving cabinet with its wheel, in a game center"></td>
    <td width="50%"><img src="images/tv-sets.webp" alt="Retro TV: a Commodore 1702 monitor in a bedroom"></td>
  </tr>
  <tr>
    <td align="center"><sub>More cabinets</sub></td>
    <td align="center"><sub>More TVs</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="images/game-desk.webp" alt="Game Desk: the Super Nintendo on its table with the TV, Street Fighter II Turbo read on the screen"></td>
    <td width="50%"><img src="images/game-desk-amiga.webp" alt="Game Desk: the Amiga on its desk, its disks in a box with their covers"></td>
  </tr>
  <tr>
    <td align="center"><sub>Game Desk</sub></td>
    <td align="center"><sub>Game Desk: the Amiga</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="images/retro-tv.webp" alt="Retro TV: a game on a cathode-ray television in a living room in 3D"></td>
    <td width="50%"><img src="images/arcade-room.webp" alt="Arcade Room: a token taken from the jar beside the candy cabinet"></td>
  </tr>
  <tr>
    <td align="center"><sub>Retro TV</sub></td>
    <td align="center"><sub>Arcade Room and its tokens</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="images/museum.webp" alt="Museum: a hall of the ’90s with two cases set up and their games on the walls"></td>
    <td width="50%"><img src="images/mixtape.webp" alt="Retro Music: a mixtape, its card written by hand with the titles of its tracks"></td>
  </tr>
  <tr>
    <td align="center"><sub>Museum</sub></td>
    <td align="center"><sub>Mixtapes</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="images/search.webp" alt="The search: “konami on nes” understood as Konami and the NES"></td>
    <td width="50%"><img src="images/control-panel.webp" alt="Street Fighter II’s control panel: an 8-way lever and 6 buttons, each described"></td>
  </tr>
  <tr>
    <td align="center"><sub>A search that understands</sub></td>
    <td align="center"><sub>Arcade control panels</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="images/card-binder.webp" alt="Card Binder: Super Mario Bros. 3 as a gold collector's card, held up out of the binder"></td>
    <td width="50%"><img src="images/game-shelf.webp" alt="Game Shelf: the Super Mario World box taken from the bookcase"></td>
  </tr>
  <tr>
    <td align="center"><sub>Card Binder</sub></td>
    <td align="center"><sub>Game Shelf</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="images/pixel-diorama.webp" alt="Pixel diorama: Super Mario World's screenshot made of little 3D cubes"></td>
    <td width="50%"><img src="images/phone.webp" alt="The phone: a page of 16-Bit Gazette in 3D, with Super Mario World, the game it speaks of, below"></td>
  </tr>
  <tr>
    <td align="center"><sub>Pixel diorama</sub></td>
    <td align="center"><sub>Newsstand on the phone</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="images/shelf-turned.webp" alt="Game Shelf: the view turned with the right button, looking along the shelves of boxes"></td>
    <td width="50%"><img src="images/desktop-mode.webp" alt="Desktop Mode: the app full screen, like a console"></td>
  </tr>
  <tr>
    <td align="center"><sub>Game Shelf: look along the shelves</sub></td>
    <td align="center"><sub>Desktop Mode</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="images/people.webp" alt="The people behind the games: a composer's career as an animated score"></td>
    <td width="50%"><img src="images/journeys.webp" alt="A gaming journey: platformers in a row, each step with a note"></td>
  </tr>
  <tr>
    <td align="center"><sub>The people behind the games</sub></td>
    <td align="center"><sub>Gaming journeys</sub></td>
  </tr>
</table>

**Library**
- A cover grid, a list or a **timeline** of your systems year by year, fast even with tens of thousands of games. Changing view, or the size of the covers, the games in sight glide to their new place.
- **Collections** in a showcase of their own, as banners, a grid or a mosaic, each with two lines and a picture.
- A **page for every game** that fills the window with its artwork and its video, a 3D cover and its box on a glass shelf.
- **Default covers** for the games that have none, in the style of their system's boxes.
- A **company map**: the developers and publishers of your games where they are in the world, and the people who make games on their own.
- **The people behind the games**: composers and designers, each career an animated score or blueprint, with the soundtrack a click away.
- **Gaming journeys**: games in a row, a note for each step, shared as a .zip with no game files.
- A **search that understands** phrases like *Konami on NES* or *racing 80s*, and forgives typos and words typed together (*megaman ii* finds Mega Man 2), a bar that always tells you what you are seeing, filters, saved filters and **favorites**.
- **Favorite systems** at the top of the sidebar, groups that fold, or the sidebar as a column of icons.
- **Magazine scores**: what Famitsu, EGM, CVG and other magazines gave your games, as stickers, and the **masterpieces**.
- Video and screenshots on hover, and games compared side by side.
- A **command palette** (<kbd>Ctrl K</kbd>): games, systems, views, settings and actions in one box.
- **More like this** on every game’s page: the same series, developer or genre.

**Scenes**, a showcase at the foot of the sidebar
- **Game Desk**: about a hundred computers and consoles in 3D on their desk, true to the real ones, with their drive and monitor. Find a game in its boxes by typing its name or letter by letter, as in a telephone book, put it in the machine, and it starts on the monitor, with Retro TV's three shaders. Put the desk in a room with windows, with the weather and the hour you like.
- **Retro TV**: your games' videos on a cathode-ray television in a room in 3D, with channels and zapping, 17 TVs (famous ones too), 9 rooms and LEDs behind the set. Out of the windows, the hour and the weather: clear, rain, wind, storm or snow, with its sounds. Beside the set lie the last game you played, the last magazine you read and the last cassette you heard: pick them up, turn the cartridge, leaf through the magazine page by page by hand. Three CRT shaders: the classic tube, the electron beam line by line, or the phosphors at full strength for OLED screens. Press Play and the game runs right there, on the TV.
- **Arcade Room**: your arcade games on a cabinet in an ’80s arcade in 3D: candy ones in four colors, an upright, a cabaret, a widebody, a fibreglass one or a driving cabinet with its wheel. Take a token from the jar beside it: into the coin slot, and the game starts on the cabinet. For vertical games the monitor turns. Both rooms move with a joypad too.
- **Under the Covers**: your handheld games inside their own console in 3D, under the covers, in the car at night or under the umbrella. Take a game from its box to see it close up, and it goes into the console; look at the console from every side, right up to its screen; turn the light off and the screen lights the blanket. You play them right there.
- **Card Binder**: your favorites as 3D collector's cards, bronze, silver or gold by your RetroAchievements.
- **Retro Music**: your games' soundtracks on cassette, in a 3D tape player, and your own **mixtapes** with a card written by hand.
- **Museum**: halls by decade that you set up, each case a system in a year with its games on the wall; walk through it with the keyboard, the mouse or a joypad.
- **Game Shelf**: a 3D bookcase of the real boxes of each system and region, at their true size, with the photos of their real spines. Come close with the wheel, turn the view to look along the shelves; open a box, hold the cartridge or disc, read the manual.
- **Pixel diorama**: every screenshot made of little 3D cubes, one per pixel, with real shadows.
- **Trophy Room**: a crystal cup in 3D for every game in which you unlocked a RetroAchievements achievement, filling with gold with every one, the game’s box beside it.
- **Newsstand**: your PDF magazines in piles on a lacquered desk in 3D, under an architect’s lamp, to leaf through page by page, each page linked to the games it speaks of.

**Details and media**
- Edit titles, descriptions, dates, genres and ratings, one game or many at once.
- Covers, screenshots, videos and manuals: drag, paste, or pick them from the web.
- Automatic scraping from **ScreenScraper**, with **IGDB** as an extra source. A game it doesn’t find, you choose among the ones it could be; and a game’s metadata can be reset to start over.

**Versions and formats**
- One game in several regions or kinds of file (for example LHA and ADF), duplicates joined in a click.
- Arcade games split by **MAME ROM Set**.

**Frontends**
- Connect <img src="images/frontends/es-de.png" width="20" height="20" align="top" alt=""> **ES-DE**, <img src="images/frontends/mister.png" width="20" height="20" align="top" alt=""> **MiSTer FPGA**, <img src="images/frontends/retroarch.png" width="20" height="20" align="top" alt=""> **RetroArch**, <img src="images/frontends/retropie.png" width="20" height="20" align="top" alt=""> **RetroPie** or <img src="images/frontends/batocera.png" width="20" height="20" align="top" alt=""> **Batocera**.
- Install and uninstall games with one click, seeing the free space left where the frontend keeps them, and bring into the archive the games only the frontend has.
- **Update the MiSTer** with update_all from the app, and see what changed.
- **Browse the files** of a MiSTer, a RetroPie or a Batocera on your network: send, receive, rename and delete them.
- **Your GOG library** beside the archive: browse it, install and play, and keep GOG's offline installers in the archive.
- **Play** straight from the app, wherever the game is installed.
- **Emulators and commands**: choose the emulator and the command line Play starts a system’s games with, or give a single game its own.

**Playing**
- A **power-on ritual**: press Play and the console takes the game and turns on.
- **Controls at a glance**: what each button of the original pad does in a game, shown before you play.
- **Speedrun**: try a run against the clock, with splits on the keypad and a video of the game, your webcam and the splits.
- **Continue playing**, **On this day** and a wheel that answers *What should I play today?*
- **Desktop Mode**: the app full screen, played with a joypad, with the games’ videos when you leave it alone.
- **Desktop Mode themes**: change its colors, fonts, music and even how each screen is laid out, or [make your own](https://retroplay-gamemanager.com/themes/).
- **Play time** for every game, and **your retro year** told as a story, down to a card to share.
- **Cheats** for RetroArch, from the libretro database, on as the game starts.
- **Your phone as a remote**: browse and start games from the sofa, read your magazines in 3D, then a second screen with your notes, the manual and the cheats while you play.
- **Discord status**: your friends see what you’re playing.
- **Saves** kept safe in the archive, so you play on the <img src="images/frontends/mister.png" width="20" height="20" align="top" alt=""> **MiSTer** and go on with your PC.
- **DIP switches** and **control panels** for arcade games: lives, coins and difficulty; the lever, the buttons and what each one does.
- **Map the buttons** for RetroArch on the original pad of every system, for one game or a whole system.

**Tools**
- **Add games** from a folder of ROMs: copied into the archive, or moved, so they don't take twice the space (on the archive's own disk the move is instant). Prototypes, betas, hacks and alternates can stay out; a ScummVM game comes with its whole folder.
- **Verify with DATs** (No-Intro, Redump, MAME…): check your dumps and see what is missing.
- **Export** games to a .zip and **import** them into another archive, or make them ready on a **USB stick** for Batocera, RetroPie or MiSTer FPGA, without connecting it.
- **Export / Import** the metadata, the collections or the magazines alone, without the game files: in another archive the games are found again by path or by the CRC of their files.
- An **archive report** in one picture, and your **RetroAchievements**, with their own Trophy Room.
- **Check archive**: find and delete the media no game uses any more.
- An **MCP server**: an AI assistant like Claude Code can search, fix and install games for you. The app lists every tool, each with a question to ask.

The app is in **English** and **Italian**, with light and dark themes. If you like, it starts with Windows and waits beside the clock.

## Getting started

1. **Open or create an archive**: the folder that will hold your games. → [guide](https://retroplay-gamemanager.com/guide/open-archive/)
2. **Add games** from a folder of ROMs. → [guide](https://retroplay-gamemanager.com/guide/add-games/)
3. **Scrape** them with ScreenScraper to get titles, dates, covers and videos: many features need them. → [guide](https://retroplay-gamemanager.com/guide/scraping/)
4. **Connect your frontend** and install the games you want to play. → [guide](https://retroplay-gamemanager.com/guide/es-de/)

Every task is explained in the [**guide**](https://retroplay-gamemanager.com/), each with a short animation of the real app.

## Help and feedback

- Questions? Start from the [common questions](https://retroplay-gamemanager.com/guide/faq/).
- Found a bug or have an idea? Open an [issue](https://github.com/gerrykeys/retro-play-game-manager/issues).

## Support the project

If you like Retro Play Game Manager, you can say thanks with a coffee:

<a href="https://ko-fi.com/gerrykeys"><img src="https://ko-fi.com/img/githubbutton_sm.svg" alt="Buy me a coffee on Ko-fi" height="36"></a>
