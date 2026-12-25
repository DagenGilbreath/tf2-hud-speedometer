# TF2 HUD speedometer

A HUD-based speedometer for Team Fortress 2. It shows your horizontal speed in hu/s.

**This is not a full HUD**. You add it to the HUD you already use by copying in two folders and adding one line to a file.

## Screenshots

Running at 300 hu/s:

![Speedometer reading 0300](screenshots/running.jpg)

Standing still:

![Speedometer reading 0000](screenshots/standing.jpg)

## Install

You need a custom HUD that is a normal folder in `Team Fortress 2/tf/custom/`. If yours is a single `.vpk` file, extract it to a folder first and move the `.vpk` out of `custom`.

1. **Back up your HUD folder.**

2. **Copy the files.** Copy `materials` and `resource` into your HUD folder (ex. `C:\SteamLibrary\steamapps\common\Team Fortress 2\tf\custom\<hud>`). Choose to merge folders if asked. You should end up with:

   ```
   tf/custom/<your HUD>/
     info.vdf
     materials/vgui/replay/thumbnails/speedometer/   (5 files)
     resource/ui/speedometer.res
   ```

3. **Load the speedometer.** Edit `<path to your hud>\resource\ui\hudplayerclass.res` and add this as the very first line:

   ```
   #base "speedometer.res"
   ```

   Leave the rest of the file alone. It should now look like this:

   ```
   #base "speedometer.res"

   "Resource/UI/HudPlayerClass.res"
   {
       ...
   ```

   If the file already has other `#base` lines, keep them and add this one above them.

4. **Start TF2** and load a map. On flat ground, Scout should read 400 hu/s and Pyro 300 hu/s.

### If your HUD has no `hudplayerclass.res`

You're using TF2's default HUD. Use a VPK viewer such as [GCFScape](https://nemstools.github.io/pages/GCFScape-Download.html) to open `Team Fortress 2\tf\tf2_misc_dir.vpk`, extract `resource\ui\hudplayerclass.res` into your HUD's `resource\ui\` folder, then do step 3.

### Updating your HUD

A HUD update may replace `hudplayerclass.res`. If the speedometer disappears, repeat step 3.

## Troubleshooting

| Problem | Try this |
|---|---|
| Nothing shows | Check that the `#base` line is in the right file, and that `speedometer.res` is in the same folder as it |
| Purple and black squares | The `materials` folder is in the wrong place. Compare it with step 2 |
| Digits are cut off or in the wrong place | In `hudplayerclass.res`, look at the `HudPlayerClass` block. The digits are placed inside that panel, so it should be full screen: `xpos` 0, `ypos` 0, `wide` f0, `tall` 480. If your HUD uses other values, adjust the positions in `speedometer.res` instead |
| Digits are behind something | Raise `zpos` in `speedometer.res` |

## Customize

- **Position and size:** `xpos`, `ypos`, `wide` and `tall` in `resource\ui\speedometer.res`. The digits are separate
  images, `speed1` (ones) to `speed4` (thousands), so move all four together.
- **Update rate:** `$maxfpsdiv3` in all four `xspeed*.vmt` files. It counts frames, so higher is slower.
- **Digit style:** the digit images are in `xspeed.vtf`.

**Known limit:** speed is worked out from the direction of travel (horizontal), so it will display a lower speed than expected on slopes.

## Credits

- **Speedometer**, initially created by SgtPugs and further refined by PapaPeach, from [xhud](https://github.com/PapaPeach/xhud). The files in `materials\vgui\replay\thumbnails\speedometer\` are based on xhud with the following changes:
  - The square root runs 10 passes instead of 2, and only starts from 1 when there is no horizontal movement. Before, moving less than 1 unit per frame (under about 340 hu/s at 340 FPS) showed total speed plus 1.
  - The upper limit is total speed plus 0.5 instead of plus 1, so it rounds to the nearest unit.
  - Moved speedometer from `hudlayout.res` to the player class panel, so it gets hidden when dead or spectating.
- Background thread: [Horizontal Velocity HUD Speedometer](https://www.teamfortress.tv/61875/horizontal-velocity-hud-speedometer). Seriously impressive stuff. 
- Originally put together / tested on / developed for [ahud](https://github.com/n0kk/ahud) by n0kk. 
