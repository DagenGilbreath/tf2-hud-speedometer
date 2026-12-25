# TF2 HUD speedometer

A customizable HUD-based speedometer for Team Fortress 2. It shows your horizontal speed in hu/s.

**This is not a full HUD**. You add it to the HUD you already use by copying in two folders and adding one line to a file.

## Screenshots

From 0 to 3500 hu/s as Soldier with [linear colors](#color-modes):

![Digits counting from 0000 to 3500, going from white to green, blue and purple](screenshots/speedup.gif)

In game, running at 300 hu/s as Sniper:

![Speedometer reading 0300 near the bottom of the screen](screenshots/running.jpg)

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

You're using TF2's default HUD. Use [GCFScape](https://nemstools.github.io/pages/GCFScape-Download.html) to open `Team Fortress 2\tf\tf2_misc_dir.vpk`, extract `resource\ui\hudplayerclass.res` into your HUD's `resource\ui\` folder, then do step 3.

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
- **Update rate:** `$refreshrate` in all four `xspeed*.vmt` files, in updates per second. Higher is faster but harder to read. TF2 updates movement about 66 times a second, so going above that gains almost nothing. Use the same value in all four files.
- **Steadiness in the air:** `$airhold` in all four `xspeed*.vmt` files is the largest variance in hu/s^2 to ignore (25 means 5 hu/s). Set it to 0 to show every change at the expense of a more jittery output.
- **Delay on doubtful changes:** most sudden changes show right away. `$jumpwait` in all four `xspeed*.vmt` files is how long to wait when one might be a false reading, in ms^2 (441 means 21 ms). Lower is faster, but crouching in the air may cause brief dips.
- **Color:** see [Color modes](#color-modes).
- **Digit style:** the digit images are in `xspeed.vtf`.

**Known limit:** speed is worked out from the direction of travel (horizontal), so it will display a lower speed than expected on slopes.

### Color modes

The settings are at the top of all four `xspeed*.vmt` files. Use the same values in all four, then run `hud_reloadscheme` in the console to see changes.

| `$colormode` | What it does |
|---|---|
| 0 | Off. The digits stay white |
| 1 (default) | Linear. White up to your class's running speed, then shifts to green at 1.2 times that (the most TF2 allows when bhopping), blue at 1200 hu/s and purple at 3500 hu/s |

Linear colors for Soldier:

![Digits going from white at 240 to green at 288, blue at 1200 and purple at 3500](screenshots/linear.png)

### Momentum Mod RocketSpeed / StickySpeed port

Two more settings show when you move about as fast as your own projectiles, which helps with timing them on jump maps for syncs. Both are off by default. 
Set one to 1 to use it instead of `$colormode` for that class (other classes will still use their selected `$colormode`, as in these modes will only affect Soldier and Demo and not mess with the other classes speedometer colors):

| Setting | Class | Blue from | Green | Blue up to |
|---|---|---|---|---|
| `$rocketspeed` | Soldier, for stock rockets (1100 hu/s) | 850 | 1050 to 1150 | 1350 |
| `$stickyspeed` | Demoman, for uncharged stickies (900 hu/s) | 700 | 860 to 910 | 1200 |

![Rocket speed and sticky speed colors: white, blue, green, blue, then white](screenshots/projectiles.png)

Both settings need the [class configs](#class-configs), because that is how the speedometer knows your class.
Ported from [Momentum Mod](https://momentum-mod.org).

### Flash

`$flash` works with any mode. When it is 1 (default), the digits flash light blue when you gain speed and red when you lose it. Set it to 0 to turn it off.

![Digits flashing light blue after a speed gain and red while slowing down](screenshots/flash.gif)

### Other settings

- **Colors:** every setting ending in `color` is red, green and blue from 0 to 1.
- **Linear mode:** `$slowspeed` is the running speed to use when no class speed is set up (see below). `$bhoplimit` is where green is reached, as a multiple of running speed. `$breakspeed` and `$topspeed` are the speeds for blue and purple.
- **Rocket and sticky speed:** the settings starting with `$rocket` and `$sticky` and ending in `start` or `end` are where the color changes. 
- **Flash:** `$flashchange` is how much speed you need to gain or lose for a full flash, in hu/s. Lower is more sensitive. `$flashfade` is how fast it fades, in ms.

## Class configs

Without this step, linear mode uses Soldier's speed (240) for every class, and `$rocketspeed` and `$stickyspeed` do nothing.

TF2 runs a config file each time you pick a class. Add one line to the end of each file in `Team Fortress 2\tf\cfg\`. If a file doesn't exist, create it. If you use mastercomfig, use the class files in `tf\cfg\overrides\` instead.

| File | Line to add | Running speed |
|---|---|---|
| `scout.cfg` | `r_cheapwaterstart -0.001` | 400 |
| `soldier.cfg` | `r_cheapwaterstart -0.002` | 240 |
| `pyro.cfg` | `r_cheapwaterstart -0.003` | 300 |
| `demoman.cfg` | `r_cheapwaterstart -0.004` | 280 |
| `heavyweapons.cfg` | `r_cheapwaterstart -0.005` | 230 |
| `engineer.cfg` | `r_cheapwaterstart -0.006` | 300 |
| `medic.cfg` | `r_cheapwaterstart -0.007` | 320 |
| `sniper.cfg` | `r_cheapwaterstart -0.008` | 300 |
| `spy.cfg` | `r_cheapwaterstart -0.009` | 320 |

The running speeds are at the top of the `xspeed*.vmt` files (`$scoutspeed` and so on). They don't include weapons that change how fast you run.

Once this is set up, the color of a speed depends on your class. This is 320 hu/s:

![320 hu/s is green for Heavy and Soldier, paler for Demoman and Pyro, and white for Medic](screenshots/classes.png)

## How the signal works

HUD files can't see your class, but they can read the number set by `r_cheapwaterstart`. It is meant for water, so many maps set it too, but never below zero. The speedometer ignores anything that isn't negative and keeps the last signal it got.

The number is in thousandths, so -0.012 means 12:

- **Last digit:** the class, 1 to 9 in the order above.
- **Digits in front:** on/off switches added together, worth 1, 2, 4, 8 and so on. There is room for 17. The speedometer ignores them, so other HUD parts could use them.

## Credits

- **Speedometer**, initially created by SgtPugs and further refined by PapaPeach, this implementation forked from [xhud](https://github.com/PapaPeach/xhud). 
- Background thread: [Horizontal Velocity HUD Speedometer](https://www.teamfortress.tv/61875/horizontal-velocity-hud-speedometer). Seriously impressive stuff. 
