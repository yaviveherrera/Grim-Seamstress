# Grim Seamstress

Find the missing textures in your Sims 2 Downloads folder (the ones that flash blue in the game) and mend them, for Windows. Use the game's own original, an exact copy found on your computer, or sew a new one from a fabric or any picture. Your files are never edited: every repair is a new file you can take out again.

Version 0.9 (beta). Made by Yavive Herrera (RRH on Nexus). Sister of Grim Sweeper.

## Before you start

Look in Create a Sim and play for a bit first. If something flashes blue, search for it in Grim Seamstress. Not everything on the list is a problem you will notice, so the program sorts it for you: Seen in the game, Small details, Probably harmless.

## What it does

- **Finds what is missing.** It reads Downloads and your game, and lists every texture that something asks for and is not there. It says what each package is (a dress, an armchair, a wall...) and shows it in 3D, as it is now and with your texture.
- **Five ways to mend:**
  - The original, when the game already has it.
  - An exact copy found on your computer: Downloads, Desktop, zip, rar, 7z and Sims2Pack files (rar and 7z need 7-Zip).
  - Search the web: it opens Google, Mod The Sims, Tumblr or the Internet Archive in your browser. Drop what you downloaded on the window and it checks if the missing piece is really inside.
  - Borrow a similar one that you already have.
  - Sew a new one from a fabric, a picture or a plain color, with the pattern drawn on top so you know where it goes. Repeat, turn, tint and light it.
- **Grim's Haberdashery:** 60 original seamless fabrics (woods, metals, fabrics, leathers, stone and curiosities), each in a softer and a realistic style, plus your own pictures and The Rag Bag, with textures from your game and downloads.
- **Skins and hair:** when a skin or a hair lost its texture, there are skin tones, and hair in 4 shapes and 17 colors.
- **Hair by age:** shows for which ages each hair works, fails or is missing, and makes the other ages from one that works, resized to the head, with sliders and a 3D view.
- **Who has what:** search a Sim, a lot, an object or a file name, and see who wears it or where it is, with the neighborhood.
- **Works with Grim Sweeper:** if you have it, Grim Seamstress also checks the mods it took out of Downloads. You can use only the missing piece or put the whole mod back.
- **Languages:** English and Español.

## How to use it

Windows 10 or 11, 64 bit.

1. Close the game.
2. Unzip the release and run `GrimSeamstress.exe`. It opens in its own window (Edge or Chrome in app mode) and finds the game by itself. If it does not, choose the folder in Folders.
3. Pick something from the list, choose how to mend it and press **Sew it in**.
4. Open the game and look. If you do not like it, press **Unpick**.

SmartScreen may warn the first time, because the program is not signed: More info, Run anyway.

## Grim Tags (optional)

A small plugin that shows the file name of each thing inside the game, so you can type it in "Who has what". Hold the cursor over a thumbnail in Create a Sim, or pick something in Buy or Build and read its description. "The Sims 2" means it comes with the game.

- Only for `Sims2EP9.exe` 1.17.0.66 (Mansion and Garden, the Ultimate Collection). On any other version it changes nothing.
- Install: copy `dsound.dll` and `GrimTags.ini` to the `TSBin` folder that has `Sims2EP9.exe`. If there is already a `dsound.dll`, it belongs to another mod, so do not replace it: use `GrimTags.asi` in `TSBin\mods` with Sims2RPC. Use only one of the two.
- Remove: delete those files. The game's exe is never changed on disk.

## What it writes

- `Downloads\GrimSeamstress`: one new package for each repair.
- `Documents\EA Games\GrimSeamstress_Unpicked`: the repairs you took out.
- `Documents\EA Games\GrimSeamstress_My Fabrics`: your own pictures.
- Its settings, in `%APPDATA%\GrimSeamstress` and `%LOCALAPPDATA%\GrimSeamstress`.

It never edits or deletes your downloads, and it only reads your neighborhoods. The one thing it moves is a mod that Grim Sweeper took out, when you ask to put it back, and never over another file.

## Privacy and safety

- The program never connects to the internet. The search buttons only open your usual browser.
- Its page is served on your own computer only (127.0.0.1), with a random key.
- Go standard library only: no third party packages.
- The full source is in this repository.

## Known limits

- This is a beta. It was tested on copies of real game and mod files, so keep a backup of Downloads and tell me what you find.
- It cannot tell who uses fences, roofs, ground paints, neighborhood decorations, default replacements or gameplay mods. Inventories and closets are not read.
- Hair by age does not turn a women's hair into a men's one, or the other way. The new ages need the original hair file to stay in Downloads.
- Grim Tags: walls, floors, fences and roofs may show another name, or nothing.

## Please share with care

Repairs made with The Rag Bag or with the game's skins use textures that belong to EA and to other creators. Keep those for your own game. The 60 fabrics and the drawn hair are original.

## How to build it

**Grim Seamstress** needs Go 1.24 or newer:

    python3 fabrics.py
    GOOS=windows GOARCH=amd64 go build -trimpath -ldflags "-s -w -H windowsgui" -o GrimSeamstress.exe .
    npm install resedit && node icon.mjs

`fabrics.py` draws the fabrics (needs numpy, opencv and Pillow). `icon.mjs` puts the icon in the exe. `BUILD.md` says what each file does.

**Grim Tags** is in `grim-tags`: run `sh build.sh` (needs the ziglang package from pip, and lld).

## Credits

- Made by RRH (Yavive Herrera). Much of the code was written with the help of AI (Claude by Anthropic).
- Not affiliated with or endorsed by Electronic Arts. The Sims is a trademark of Electronic Arts.

Also by RRH: Grim Sweeper, Grim Gramophone and Grim Scribe.
