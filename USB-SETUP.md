# Diablo + Hellfire USB setup

## 1. Prepare the flash drive

1. Download **`Diablo-Hellfire-Fluid-U1-v0.1.0-lab.zip`** from Releases.
2. Extract it on your computer. Copy the extracted **`Diablo + Hellfire`** folder to the root of your flash drive.
3. Open your installed GOG **Diablo** folder and copy its full-size **`DIABDAT.MPQ`** into **`Diablo + Hellfire`** on the drive.
4. For Hellfire, also copy **`hellfire.mpq`**, **`hfmonk.mpq`**, **`hfmusic.mpq`** and **`hfvoice.mpq`** from the installed **`Diablo/hellfire/`** folder into that same folder on the drive.

All five files go alongside the manifest. Leave the archives intact. Classic Diablo needs only `DIABDAT.MPQ`. The expansion uses the four extra files. [DevilutionX installation guide](https://github.com/diasurgical/DevilutionX/blob/1.5.5/docs/installing.md)

```text
USB drive/
└── Diablo + Hellfire/
    ├── fluid-game.json
    ├── bin/
    ├── lib/
    ├── devilutionx.mpq   ← included in the download
    ├── DIABDAT.MPQ       ← from your installed Diablo folder
    ├── hellfire.mpq      ← from the installed hellfire subfolder
    ├── hfmonk.mpq
    ├── hfmusic.mpq
    └── hfvoice.mpq
```

On Windows, if the drive is `E:`, the main archive goes to `E:\Diablo + Hellfire\DIABDAT.MPQ`. The real GOG main archive should be hundreds of megabytes. A zero-byte `DIABDAT.MPQ` from a subfolder cannot load the game.

## 2. Add the game on the U1

1. Use a Fluid build that includes portable USB Games and a working Mali runtime. Enable **Root Access**, connect a USB pad and keep the printer idle.
2. Plug in the flash drive, then select **Fluid Labs → Games → Add game**.
3. Open **Diablo + Hellfire**, choose **Use this folder**, then **Play from USB** and select the new entry from Games.
4. When both games’ data are present, DevilutionX can offer **Diablo** or **Hellfire** according to its Game Mode setting.

### Controller

- Use the **D-pad** or **left stick** to navigate menus. Movement and the other game actions use the native DevilutionX controller mapping.
- On the name-entry keyboard, **A / Cross** types the selected character, **X / Square** deletes, **Y / Triangle** confirms, and **B / Circle** goes back. Use the D-pad or left stick to select a character.
- To return to Fluid, use **Quit Game** from the game menu. Leave the drive connected until Fluid returns. Saves go to printer storage.

If the picker does not recognise the folder, check that `fluid-game.json` is next to `bin` and `lib`. If DevilutionX shows a data-file error, check the exact MPQ names and that the files sit alongside the manifest.
